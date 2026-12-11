# ALTER TABLE ADD COLUMN 锁面与"秒加"条件（alter-table-instantly）

> 服务分类：admin（DDL 安全操作）、troubleshooting（加字段把业务堵死）；
> 操作配方见 `admin/howto-add-column-safely.md`，本篇讲**为什么**——
> 什么情况毫秒级、什么情况变成持锁全表重写

## 概述

`ALTER TABLE ... ADD COLUMN` 顶层取 **AccessExclusiveLock（8 级）**，
与该表的全部 SELECT/DML 互斥。锁本身是元组级快操作，真正的风险在两处：
① 排队头阻塞——AEL 请求等锁期间，其后到达的该表一切请求全部排队；
② 非"秒加"路径触发**持锁全表重写**（ATRewriteTable），大表上 AEL
持续数分钟到小时级。openGauss 内核有 alter-table-instantly 机制，
满足条件时只改 pg_attribute 一行，不动数据页。

## 锁面（源码定论）

- DDL 默认最高锁：`AlterTableGetLockLevel` 初始 `lockmode =
  AccessExclusiveLock`，注释明言"9.1 dev cycle 后所有 DDL 重回
  AccessExclusiveLock"（tablecmds.cpp:8262，"default lock mode of DDL
  is the highest mode 8"）
- 单机形态逐子命令定级走 `GetPartitionLockLevel`（tablecmds.cpp:8227）：
  **只有分区级 DDL**（PARTITION_DDL_CMD，如 add/drop partition）降为
  ShareUpdateExclusiveLock，**AT_AddColumn 仍取 AccessExclusiveLock**
- 与 8 级锁冲突的是 1~7 级全部模式 ⇒ AEL 请求在锁队列等待时，
  后续到达的该表 SELECT 也会排在它后面（排队头阻塞）——
  这就是 DDL 必须配 `lockwait_timeout` 的机制根源

## 锁超时两参数：lock_timeout（哑）与 lockwait_timeout（实）★真机定论

**OG 树**：`lock_timeout` 不存在（全树 grep 0 命中；OG 基于 PG9.2，
lock_timeout 是 PG9.3 引入、OG 未合入）；`lockwait_timeout`
（guc_storage.cpp:1600）默认 1200000ms、PGC_SUSET，生效点
proc.cpp:2155（needWaitTime=Max(1000, timeout-deadlock_timeout)，
下限约 1s）→ DS_LOCK_TIMEOUT（:3114）→ ereport（:2121）。

**VastBase 真机（env-A，Build 9，2026-12-02 实测）**：
VastBase 分支把 `lock_timeout` 合进来了（`show lock_timeout` 返回
默认 20min）——但**三条路径全测出哑参数**：

| 探针 | 场景 | lock_timeout=2s | lockwait_timeout=2s |
|---|---|---|---|
| T1/T2 | DDL 等表锁（对方持 ShareLock 8s） | 不触发，等满 6s 拿锁 | ~1s ERROR |
| T6 | 行级锁冲突（同元组 update） | 不触发，等满 6s | — |
| T8 | 持锁阶段（先拿 AEL 再 sleep 6s） | 不触发，持满 6s | — |
| T7 | 同设 2s/1s，DDL 等表锁 | — | lockwait 赢 |

lockwait_timeout 触发时报
`ERROR: Lock wait timeout: thread ... waiting for AccessExclusiveLock
on relation ... after N ms`，**DETAIL 带堵你的线程 PID+语句+持锁
模式**——超时后 DDL 退出、锁队列放行，排队头阻塞解除；实测下限
~1s（设 2s 报 1009ms）。兄弟参数 `update_lockwait_timeout`
（默认 120000ms）只管同元组并发更新，与 DDL 无关。

**运维口径**：防"等锁排队堵业务"只认 `lockwait_timeout`；
`lock_timeout` 名字在、值能设、路径不接（Build 9 实测三路全哑），
不可依赖。两参数都只管**等锁阶段**——拿锁后的执行（重写）谁也
管不了，那是秒加三查的辖区。

## 秒加条件（shouldUpdateAllTuples，tablecmds.cpp:7740）

返回三态，决定走不走重写：

| 返回 | 条件 | 动作 |
|---|---|---|
| DEFAULT_NOT_NULL_CONST | 非空常量默认值且下列三条全过 | **只改 pg_attribute.attinitdefval 一行**（updateInitDefVal，:7860/:13514），毫秒级 |
| DEFAULT_NULL | 无默认值或默认值实际为 NULL | 什么都不做（:13532 注释 "nothing to do"），毫秒级 |
| DEFAULT_OTHER | 下列任一条不过 | 走 ATRewriteTable 全表重写 |

三条前置（任一不过即 DEFAULT_OTHER → 重写）：

1. **类型在支持表内**（:7749 hardcode 白名单）：bool / bytea / char /
   int8 / int2 / int4 / text / float4 / float8 / abstime / reltime /
   tinterval / bpchar / varchar / numeric / date / time / timestamp /
   timestamptz / interval / timetz / int1 / smalldatetime。不在表内
   （如 json、数组、自定义类型）→ 重写
2. **默认值表达式不含 volatile 函数**（:7802 `contain_volatile_functions`）：
   now() / random() / nextval 等 → 重写
3. **默认值物理长度 < 128 字节**（ATT_DEFAULT_LEN，tablecmds.h:32；
   判定在 :7837 `len >= ATT_DEFAULT_LEN` 即 tooLong）：长字面量
   （如长中文字符串默认值，UTF8 每汉字 3 字节，43 个汉字即越线）→ 重写

**★VastBase 真机实测与 OG 树的分歧（env-A Build 9，2026-12-02）**：

- `default now()`（volatile）**也走秒加**：3M 行表 91ms 完成，
  `count(distinct t)=1`——老行全读 **DDL 时刻的同一时间戳**
  （initdefval 存的是求值结果）。OG 树逻辑 volatile 必重写，
  VastBase 分支显然改了门控——**业务语义必须知情**：秒加的
  now() 不是"每行插入时刻"，是"加列时刻"，且永不变化
- 300B 长默认值触发全表重写：3M 行 **59 秒**（持 AEL 全程）——
  128B 门控在 VastBase 真机同样存在
- volatile 门控差异 ⇒ 在 VastBase 上做"重写时长预估"不能照 OG
  源码推，冷门类型/超长默认值仍按"必重写"预案；
  now()/常量默认值按秒加预期

独立硬规则：

- `DEFAULT nextval(...)` **直接报错**不支持（:13471，"It's not supported
  to alter table add column which default with nextval expression"）——
  加自增列请建 sequence + 列默认值分两步，或新建表迁移
- 常量默认值 + NOT NULL：`testNotNull = false`（:13517）——默认值已保证
  非空，不追加 Phase3 全表校验；无默认值的 NOT NULL 则要全表校验
- 短元组老行读新列 = 读 attinitdefval（heaptuple.cpp:1605 分支 5，
  见 `heap-tuple-attr.md`）——**不回填老元组**是设计行为，
  "老行新列=默认值"不是异常

## 重写路径的代价

DEFAULT_OTHER 时 `ATExecAppendDefValExpr(..., addcolumndef=true)` 置
`tab->rewrite`，Phase3 `ATRewriteTables`（tablecmds.cpp:9684）逐元组
重写全表与 toast：全程持 AEL（期间该表读写全停）、临时占用约两倍
表空间。**量级锚（env-A 实测）：3M 行 59 秒**——线性外推 100M 行约
30~50 分钟量级（同一硬件同一路径，粗估用）。触发后该批 subcommand
里其他列操作一并走重写（tab->rewrite 是整条 ALTER 的属性，:13482
分支）。**没有任何锁超时能打断重写阶段**——这是"秒加三查"成为
大表唯一真闸门的根源。

## 判读要点

- "加字段把整表锁死几十分钟"九成是踩了 DEFAULT_OTHER 三条之一——
  先查默认值是不是 volatile / 类型冷门 / 字面量过长
- 带常量默认值秒加后立刻 `\d+` 能看到默认值、老行也读出默认值，
  都来自 attinitdefval，物理页没动——表大小不变可作秒加成功的旁证
- 排队头阻塞：DDL 报 lock timeout 挂掉后，排队在它后面的请求立即
  放行——短痛，优于无超时硬等把业务堵死
- 分区表对父表 ADD COLUMN 会 recurse 到各分区，仍是 AEL；
  单独 add/drop partition 才是 SUEL

## 版本注记

- 2026-12-02 精读 openGauss 6.0.0 树（tablecmds.cpp 行号均本树实取）+
  **env-A（Build 9）真机实测闭环**（T1~T9 七探针：锁超时两参数
  三路径+秒加/重写量级，矩阵见上文表格）；★OG 树"volatile 必重写"与
  VB 真机"now() 也秒加"相左，以实测为准并记录为分支差异
- 欠账①：env-A（Build 8）实例当日未起，两实例双测未完成，
  Build 8 上锁超时/秒加行为待补测对账；欠账②：`lock_timeout` 在
  VastBase 内部是否有任何生效路径（如分布式 CN）未测，单机三路径已
  定论为哑；欠账③：其余类型（json/数组）在 VB 上的重写行为未逐类实测，
  按 OG 白名单预案处理
- 行存表结论；CU 表（列存）默认值只更新目录不重写数据（:13560 注释），
  temp 表与 `tab->rewrite` 已置的分支逻辑不同，此处不展开

## 来源

- openGauss 6.0.0 树（2026-12-02 精读，lockwait_timeout 节 2026-12-02
  二轮补源码）：tablecmds.cpp:7723-7857
  （三态枚举+shouldUpdateAllTuples 全文）、:7860 updateInitDefVal、
  :8211-8234（AlterTableInternal 锁级+GetPartitionLockLevel）、
  :8262 AlterTableGetLockLevel（DDL 默认 AEL 注释）、:9684 ATRewriteTables、
  :13471 nextval 报错、:13482-13532（ATAddColumn 默认值分派全链）、
  tablecmds.h:32（ATT_DEFAULT_LEN=128）；guc_storage.cpp:1600/:1615
  （lockwait_timeout/update_lockwait_timeout 定义）、proc.cpp:2155/:3114/
  :2121（超时生效链+DS_LOCK_TIMEOUT+ereport）；`"lock_timeout"` OG 全树
  grep 0 命中（2026-12-02 实取）
- env-A 实测（2026-12-02，su - <实例用户> 双会话锁冲突脚本）：
  T1~T9 矩阵——lock_timeout 三路径哑、lockwait_timeout 生效报文、
  now() 秒加 91ms/distinct=1、300B 默认值重写 59s/3M 行
- heaptuple.cpp:1605 短元组默认值（引 `heap-tuple-attr.md`，2026-11-05 对齐）

## 知识网

本节点的关系与导航路径见 `../KNOWLEDGE-GRAPH.md`。
