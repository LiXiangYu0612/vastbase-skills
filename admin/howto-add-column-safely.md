# how-to：生产环境安全给表加字段

> 系列定位：**how-to 系列**（admin/，操作配方层）——机制原理引 internals，
> 本篇只讲可执行步骤。机制本体的源码定论见
> `internals/alter-table-add-column.md`。

## 适用场景

重要生产库上对在线业务表执行 `ALTER TABLE ... ADD COLUMN`，
要求对业务影响最小、失败可控、有回退路径。

## 风险清单（为什么不能裸跑）

1. **锁面**：ADD COLUMN 取 AccessExclusiveLock（8 级），与该表一切
   SELECT/DML 互斥
2. **排队头阻塞**：DDL 等锁期间，其后到达的该表请求全部排队——
   无超时硬等 = 一条 DDL 把整表业务堵死
3. **全表重写**：默认值带 volatile 函数 / 类型不在支持表 / 字面量
   ≥128 字节 ⇒ 持锁全表重写，大表上分钟到小时级（秒加条件三查见
   `internals/alter-table-add-column.md`）

## 步骤一：前置检查（低峰窗口执行）

必查三条（2 是决定性的——DDL 的 AEL 只和这张表上已持有的锁冲突；
3 不能省——prepared 事务持锁时 pg_locks 里 pid 为空，join 不到
pg_stat_activity，1/2 都看不见它）：

```sql
-- 2.【必查】该表当前持锁会话。granted 必须过滤：
--    false=等锁排队的不是持锁者，不过滤会误报
SELECT l.pid, a.usename, l.mode, a.state,
       now()-a.xact_start AS xact_age, a.query
FROM pg_locks l JOIN pg_stat_activity a ON a.pid = l.pid
WHERE l.relation = '目标表名'::regclass AND l.granted;

-- 2b.【可选】已在排队的锁（非空=队列已有拥堵，你的 DDL
--     会排在这些后面，考虑先处理源头）
SELECT l.pid, a.usename, l.mode, a.state, a.query
FROM pg_locks l JOIN pg_stat_activity a ON a.pid = l.pid
WHERE l.relation = '目标表名'::regclass AND NOT l.granted;

-- 3.【必查】prepared 事务挂锁（pid 为空，1/2 看不见）
SELECT gid, prepared, owner FROM pg_prepared_xacts;

-- 1.【可选加检】长事务/空闲事务风险扫描——抓"此刻没锁这张表、
--    但可能 ALTER 进行到一半来写它"的长批任务；分区表必跑
--    （有人直连单分区查询时锁挂在分区 oid 上，按父表查 2 看不到）
SELECT pid, usename, state, now()-xact_start AS xact_age, query
FROM pg_stat_activity
WHERE state <> 'idle' AND xact_start < now() - interval '5 min'
ORDER BY xact_start;
```

查出的持锁长事务先处理（协调业务提交/终止），空了再动 DDL。

## 步骤二：默认值设计三查（决定是秒加还是重写）

新列要带默认值时，逐条自查：

1. **常量优先**——常量默认值稳走秒加；`now()` 在 VastBase 实测
   也走秒加（Build 9），但语义必须知情：**老行读到的都是加列
   时刻的同一时间戳**，不是各行插入时刻——业务能接受才用，
   不能接受就先加 NULL 列再分批 UPDATE 回填；
   random() 等其他 volatile 函数按"必重写"预案
2. **类型在支持表内**——bool/int 族/numeric/text/varchar/bpchar/
   date/time/timestamp 族/interval 等常用类型安全；
   json/数组/自定义类型按"必重写"预案
3. **默认值字面量 < 128 字节**——超了实测必触发全表重写
   （3M 行 59 秒）；中文按 UTF8 每字 3 字节算，长注释类默认值
   拆短或干脆不带默认值

自增列（serial 类默认值）：内核对 `DEFAULT nextval(...)` 直接报错，
不支持即加——这类需求走新建表+迁移，不硬改。

## 步骤三：执行（两道闸：先查后改+超时兜底）

**第一道闸是步骤一/二的前置检查**（pg_locks/pg_stat_activity 时点
快照），**第二道闸是 lockwait_timeout**（兜两道闸之间的竞态窗口——
检查完到 ALTER 执行之间新来的长查询快照看不见，只有超时能兜）。
两层缺一不可，不能只查不设，也不能只设不查。

```sql
SET lockwait_timeout = '3s';      -- 排队超 3 秒自动放弃，放行锁队列
ALTER TABLE 目标表名 ADD COLUMN new_col varchar(50) DEFAULT 'N';
```

- ★**只认 `lockwait_timeout`，不要用 `lock_timeout`**：
  VastBase Build 9 真机实测（2026-12-02，env-A 七探针），
  `lock_timeout` 参数存在（默认 20min）但等表锁/等行锁/持锁三路径
  全部**不触发**（哑参数）；`lockwait_timeout` 实测 ~1s 即报
  ERROR，DETAIL 直接给出堵你的线程 PID+语句+持锁模式，接力步骤一。
  机制细节见 `internals/alter-table-add-column.md` 锁超时节
- lockwait_timeout 默认 1200000ms（20 分钟）——裸跑等于没设；
  PGC_SUSET 仅 DBA 会话可 SET；实测下限约 1s
- ★**会话级参数**：SET 和 ALTER 必须在**同一个会话**里执行——
  换窗口/换连接跑 ALTER，前面的 SET 白设（回落 20min=裸跑）；
  只影响当前会话，业务会话不受影响，业务账号也设不了（SUSET）；
  GUI 工具/连接池每次新建连接都回落默认值，每条连接必须重新 SET；
  最稳形态是一次性下发：`psql -c "SET lockwait_timeout='3s'; ALTER
  TABLE ... ADD COLUMN ..."`（天然同会话）
- 失败报错后**回步骤一**找出 DETAIL 里那个线程，处理后再试，
  不要调大超时硬顶
- **认清它只管等锁、不管拿锁后的执行**：大表踩了重写路径
  （实测 3M 行 59 秒，线性随表大小涨），1 秒拿到锁也会持锁
  重写到结束——大表的安全阀是步骤二的默认值三查（秒加），
  不是这个超时
- 单条 ALTER 逐条执行，不要把多个子命令拼一条（任一子命令触发重写
  会连累整条 ALTER）
- **不做自动重试循环**：失败就回步骤一预检+处理元凶，人工确认后
  再手动执行同一条命令——生产 DDL 每一次尝试都该是有预检的
  主动动作，不是脚本盲跑

## 步骤四：验证

```sql
\d+ 目标表名                     -- 新列在、默认值在
SELECT count(*) FROM 目标表名 WHERE new_col IS NULL;  -- 应回 0（const 默认值兜底）
-- 表物理大小不变 = 秒加成功（只改了目录，没动数据页）的旁证
```

老行读出新列=默认值是设计行为（短元组读 attinitdefval，不回填），
不是异常，见 `internals/heap-tuple-attr.md`。

## 回退路径

- 加错了列：`ALTER TABLE ... DROP COLUMN`（先确认无视图/函数/应用依赖）
- 大表重写已被迫启动、超预期：评估能否接受剩余时长——中途取消会
  回滚但已产生大量 WAL 与临时空间；**重写没有安全的中途降速开关**，
  唯一保险是动前把默认值三查做对
- 动 DDL 前确认有可用备份/备库（演练与失败形态见
  `backup-recovery/backup-restore-drill.md`）

## 版本注记

- 2026-12-02 立；同日 env-A（Build 9）真机实测闭环回填
  （lock_timeout 哑参数三探针、lockwait_timeout 生效报文、now() 秒加
  91ms、300B 默认值重写 59s/3M 行），机制细节与探针矩阵见
  `internals/alter-table-add-column.md`
- 欠账：env-A（Build 8）当日实例未起未双测，
  Build 8 对账待补
