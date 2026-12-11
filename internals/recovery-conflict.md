# 备库回放冲突（Recovery Conflict）与 hot standby 快照

## 概述

> 服务分类：ha（备库可读架构）+ performance（备库查询被 cancel 的判读）+
> troubleshooting（"terminating/canceling ... due to conflict with recovery"）。
> 回答：冲突有哪几类、snapshot 冲突为什么最深（Vacuum/Freeze 两条触发链）、
> 备库快照怎么维护、为什么会出现"备库连不上+主库 COMMIT 卡死"连锁、参数怎么控。

## 冲突五分类（根因总表）

hot standby 备库可读后，**查询与回放访问同一资源**即冲突：

| 类型 | 场景 | 典型报错 |
|---|---|---|
| Database | 备库连接的库已被主库 DROP | terminating connection due to conflict with recovery |
| Tablespace | 备库访问的表空间已被主库删除 | 同上 |
| Lock | 备库查询持 1 级锁，回放 DDL 要 8 级锁 | 同上 |
| **Snapshot** | 备库快照可见的元组被回放清理（Vacuum/Freeze） | canceling statement due to conflict with recovery |
| Bufferpin | 备库读页与回放写页的 pin 冲突 | 同上 |

解决框架（`max_standby_streaming_delay` 的两个选择）：优先查询（回放等）
或优先回放（查询被杀）。

## Snapshot 冲突深链

### 触发链一：Vacuum

死元组回收（手动 VACUUM / autovacuum / heap_page_prune）在主库清理了对备库
快照仍可见的元组 → 备库回放清理 XLOG 时冲突。

**不产生冲突的两类死元组**（判断冲突面的排除项）：abort 事务插入的元组
（无人可见）；同事务内 INSERT 后又 DELETE 的元组（备库无人可见过）。
只有"曾对其他事务可见、后变死"的元组才可能冲突——这也是
`latestRemovedXid` 取"本页清理死元组最大 xmax"的原因
（heapam.cpp:8066/8103 写入，备库回放侧 heapam.cpp:8785 调
`ResolveRecoveryConflictWithSnapshot`，standby.cpp:279）。

### 触发链二：Freeze（页面级）

**VB 64bit XID 的实现**：元组头仍 4 字节短 XID + 页头存 8 字节基准
（pd_xid_base/pd_multi_base），真实 XID = base + 短值。实例级 XID 耗尽解决，
但页面可表示范围为 [base, base+2^32]——**新事务 XID 超出范围时触发页面级
Freeze**：把页内旧元组 XID 改写为 FrozenXID（对一切快照可见），记录 Freeze
XLOG（含 cutoff_xid）。

**冲突机理**：备库快照 S 下某 INSERT 不可见（其事务未提交）→ 回放 Freeze
把该元组 XID 冻结为"全部可见" → **可见性被回放改变** = 冲突。

### 检测与 VB 的"暴力禁快照"

检测：回放 Vacuum XLOG 时遍历备库查询事务，比较其快照 xmin 与
latestRemovedXid（xmin ≤ latestRemovedXid = 该查询能看到被清理元组 = 冲突）。

**PG 与 VB 的关键差异**：PG 串行回放 + KnownXids 数组 → 备库快照 xmin 准确，
回放到 Vacuum XLOG 时"能看到死元组的事务都已结束"天然成立。VB 的
standbyXmin 由主库提交日志捎带（见下节），**可能比真实值小** → 上述判断不
充分 → VB 采用暴力补偿：回放 Vacuum/Freeze XLOG 期间更新
`standbyRedoCleanupXmin`（=latestRemovedXid/cutoff）与
`standbyRedoCleanupXminLsn`，**获取快照时若
standbyXmin ≤ standbyRedoCleanupXmin 且 standbyRedoCleanupXminLsn > redoEndLsn
则拒绝发快照**（procarray.cpp:1839-1840 实证）。

### 连锁事故形态（2210.5 实战，核心逻辑）

备库回放 Freeze XLOG 更新上述两变量 → 查询长事务不结束 → 回放等它
（max_standby_streaming_delay=1h）→ 条件无法打破 → **备库拒绝发快照**：
1. 新连接建立需快照访问数据字典 → **备库连不上**；
2. 备库 walreceiver 应答主库前要取一次快照（拿最新 xmin）→ 取不到 →
   不应答 → **主库同步复制 COMMIT 卡死**（synchronous_commit=on）。

处置要点：打破任一条件即可——杀备库长查询（让回放推进过
standbyRedoCleanupXminLsn）或临时放开查询限制。根治方向（文档提案）：
用 **CSN 比较**替代 xmin 比较（回放 Vacuum 时按 latestRemovedXid 查 CSN，
与各查询快照 CSN 比较）即可免禁快照；并行回放下需控制 Vacuum XLOG 在
其目标事务 COMMIT 回放完成后再回放（VACUUM XLOG 无事务边界，可能与事务
XLOG 交织——边缘触发探测不到回放期间并发获取的快照）。
XLOG_BTREE_REUSE_PAGE 只记 cutoff_xid 无 CSN，不可套用；
UStore 的回滚段回收冲突是另一族（undo 空间，默认环境不启用）。

## 备库快照的维护（三变量）

备库只有读事务，ProcArray 非真实事务，快照三要素全靠回放维护：

| 变量 | 推进方式 | 用途 |
|---|---|---|
| standbyXmin | 主库提交时把快照最小事务 ID（RecentXmin）记入 XLOG；备库回放取 max 推进 | 快照 xmin |
| latestCompletedXid | 回放事务结束日志取更大 XID 推进 | 快照 xmax |
| nextCommitSeqNo | 回放提交日志取更大 CSN 推进 | 快照 csn |

standbyXmin 滞后（可能比真实小）是禁快照暴力法的根因（见上节）。

### 并行回放下的"取快照卡住"（2026-12-11 源码定论，openGauss 6.0.0）

典型症状：并行回放（recovery_max_workers>1）期间，备库新连接/新事务一直卡在
"拿快照"，`pg_stat_activity` 等待状态为 **standby get snapshot**；老会话正常，
连接池打满。

机制（两段）：

1. **页面 worker 撞上清理类记录 → 登记清理点**：`heap2 clean` 等记录带
   `latestRemovedXid`，回放时调 `GetConflictingVirtualXIDs(limitXmin, lsn)`，
   其中 `UpdateCleanUpInfo()` 把 `standbyRedoCleanupXmin` /
   `standbyRedoCleanupXminLsn` 抬到该记录（`procarray.cpp:3080-3097`，调用点
   `:3200`；`wait_valid_snapshot` 见 `parallel_recovery/page_redo.cpp:565`）。
   然后页面 worker 自旋等 `standbyXmin >= latestRemovedXid`（或事务 lane 已推进
   越过该记录，见 `txn_trying_lsn/transed_txn_lsn` 两个判据——这是防死锁的第三条件）。
2. **后端取快照被"禁"**：`GetSnapshotData` 的备库分支是 **RETRY_GET 自旋**
   （`procarray.cpp:2117-2205`，等待状态 `STATE_STANDBY_GET_SNAPSHOT`），条件是
   `standbyXmin <= standbyRedoCleanupXmin` **且**
   `standbyRedoCleanupXminLsn > redoEndLsn` 时 `pg_usleep(100)` 重来；`redoEndLsn`
   取的是 `GetXLogReplayRecPtr()`，而并行回放下它 = **各页面 worker 已完成 LSN 的
   最小值**（被 dispatchEnd 夹住）。因此：**任何一个页面 worker 卡住，所有新快照
   都被扣住**。

为什么**串行回放**下这条概率低得多（不是"不会卡"，是去掉了乘数）：
- 串行/不吃并行时，发布位点 `redoEndLsn` 由启动线程在**应用完该条记录后立即**推进
  （`multi_redo_api.cpp:61-77` 的 else 分支，`SetXLogReplayRecPtr(ReadRecPtr, EndRecPtr)`），
  清理记录一做完窗口即关闭；并行下 `redoEndLsn` 取各页面 worker **已完成的最小值**，
  要等最慢的那个 worker 也越过该 LSN，N 个 worker 任一个落后都延长窗口。
- 串行没有 `wait_valid_snapshot` 这段 worker 自旋（该函数是 parallel_recovery 专有）；
  并行下 worker 登记清理点后自旋期间 `redoEndLsn` 不涨，新快照被扣。
- `standbyXmin` 的推进：串行与其它记录同线程顺序应用；并行走事务 lane，而事务 lane
  受"所有页面 worker 已越过"的反向闸约束 ⇒ 一个慢 worker 同时拖住 standbyXmin 与
  redoEndLsn，两条件同时满足的时刻被推后。
- ★并行下还存在**假冲突**：清理记录本身已做完，仅因别的 worker 落后而 `redoEndLsn`
  未越过 ⇒ 新快照被扣但实际无冲突。串行不会出现这种"已有进展却仍禁快照"的状态。

判读配方：
- 看 psql 的 `wait_event`：`standby get snapshot` 出现即命中本链；
- 抓重试日志：`standbyRedoCleanupXmin / standbyRedoCleanupXminLsn / standbyXmin /
  redoEndLsn` 四个数（每 0x7FFFF 次重试打一条，`procarray.cpp:2139-2143`）。判据：
  - `redoEndLsn` 不涨 → 有页面 worker 卡在 `wait_valid_snapshot`（用 gs_stack 抓
    页面 redo worker 的栈，会看到 wait_valid_snapshot 帧）；
  - `redoEndLsn` 在涨但 `standbyXmin` 追不上 `standbyRedoCleanupXmin` → 备库有
    长事务/长查询把 xmin 拖住，事务 lane 的 running-xacts 推不动 standbyXmin。
- 处置：先处理长查询（statement_timeout / 手动 cancel）；长期对策开
  `hot_standby_feedback`（让主库 vacuum 不越过备库 xmin，减少此类冲突）或调小
  `max_standby_streaming_delay` 族让冲突被 cancel 而不是卡回放。

### 根因二重（2210.5 事故复盘文档《主备hot standby特性思考》，2026-12-11 核对）

现场：备库回放 FREEZE 产生的 XLog 与查询冲突，`max_standby_streaming_delay` 配了 1 小时
→ 回放等查询；期间 `standbyRedoCleanupXmin/Lsn` 已更新，两条禁快照条件同时成立 →
**备库无法提供快照** → 新建连接取快照读数据字典失败 → **备库连不上**；同时主库同步提交
等备库应答 → **主库 COMMIT 卡住** → 集群不可用。

两个根因（都与"并行/串行"关系不同，别混为一谈）：

1. **standbyXmin 语义落后（串行也有）**：VB 没有 PG 的 KnownXids 机制，standbyXmin 靠
   主库提交日志里的 RecentXmin 推进，**可能比真实 xmin 小**，于是
   `standbyXmin <= latestRemovedXid` 会**误判**为冲突 → 禁快照。这是 PG 串行回放判据
   在 VB 上**不能直接照搬**的原因（文档 3.1 节："在VB中这样判断并非完全正确"）。
2. **并行下清理记录的相对顺序无保证（只有并行有）**：并行回放不保证 VACUUM XLog 在
   Xv 的 COMMIT XLog **之后**回放（页面 lane 与事务 lane 并发）。PG 串行时"回放到
   VACUUM XLog ⇒ 能看到死元组的事务都已回放完成"，并行失去这个性质。
   → 修复方向：①用 CSN 判定冲突（快照 csn vs latestRemovedXid 的 csn）；②**控制
   VACUUM XLog 的回放时机**，使其排在 Xv 的 COMMIT 之后（`blockbytrxn` 一类的同步机制）。

★判读口径：说"串行概率低"时，真正的原因是 ②消失（顺序有保证）＋发布位点按记录推进；
**①的误判在串行下仍然存在**，所以串行只能"降低"不能"消除"。

★**"先回放"改变的是公布时机，不是 latestRemovedXid 的值**：latestRemovedXid 是 V 记录里
携带的载荷（Xv 的 xid），回放先后不会改变它。被提前的是 `UpdateCleanUpInfo` 的
**公告**——`standbyRedoCleanupXmin/Lsn` 是单调取 max（`procarray.cpp:3080-3097`），
一旦 V 在页面 lane 上先完成，清理点就先于它所依据的 Xv 提交（L2）被公布，系统进入
"清理点已公布、依据的提交未回放"的状态。串行下回放到 V 时 L2 必已回放，不会出现。

★**VACUUM/FREEZE 在代码里确实走页面 lane，且不带任何跨 lane 同步**（根因 ② 的代码依据）：
`DispatchHeap2Record`（`dispatcher.cpp:1372`）只对 MULTI_INSERT/BCM/LOGICAL_NEWPAGE 特判，
其余 heap2 记录（`XLOG_HEAP2_FREEZE 0x00` / `XLOG_HEAP2_CLEAN 0x10`，见 `htup.h:733-737`）
落到 `DispatchHeap2VacuumRecord`（`:1351`）→ `DispatchRecordWithPages`（`:1368`）按块哈希
派给 PageRedoWorker；`XLOG_HEAP2_CLEANUP_INFO(0x30)` 只派给单个页面 worker。
这些 redo item 的 `sharewithtrxn`/`blockbytrxn` 都是默认 false（`redo_item.cpp:70-71`），
**不等待事务 lane**——对照：spgist 索引 vacuum 才置 `blockbytrxn=true`
（`dispatcher.cpp:1300-1319`，因索引无 MVCC），证明机制存在而堆表清理记录未用。
页面 worker 里唯一的等待是 `wait_valid_snapshot`（`page_redo.cpp:565`），等的是
standbyXmin 追 `latestRemovedXid`，且事务 lane 已越过该记录时会直接放行——它不是
"等 Xv 的 COMMIT 应用完"，两者不能混为一谈。

★**为什么"有查询"是决定性的（顺序已核）**：页面 worker 回放 heap2 clean/freeze 时调
`ResolveRecoveryConflictWithSnapshot()`（`standby.cpp:279`；heap2 侧五处调用：`heapam.cpp:8785/8828/8877/8911/8958`，分别属 heap_xlog_cleanup_info / clean / freeze / invalid / visible 的 redo），
它**先** `GetConflictingVirtualXIDs()` —— 内部末尾 `UpdateCleanUpInfo(limitXmin, lsn)`
（`procarray.cpp:3200` → `:3080`）把两个变量抬到这条记录 —— **然后才**
`ResolveRecoveryConflictWithVirtualXIDs(..., PROCSIG_RECOVERY_CONFLICT_SNAPSHOT, ...)`
给冲突查询发信号并等待（等待上限 `max_standby_streaming_delay`，超时才 cancel）。
所以"变量已抬、记录未回放完"覆盖**整个等待期**：有长查询时这两件事持续很久；无查询时
`GetConflictingVirtualXIDs` 返回空、函数立即返回、记录瞬间回放完、条件②秒清。

## 参数控制面（判读速查）

| 参数 | 作用 | 代价/陷阱 |
|---|---|---|
| hot_standby_feedback | 备库定期（wal_receiver_status_interval）上报最小 XID，主库 Vacuum 让步 | 主库膨胀/计划受影响；延迟回放备库同时开启更放大 |
| vacuum_defer_cleanup_age | 延迟 N 个**事务**再清理（非时间） | 量纲反直觉，效果难预期 |
| max_standby_streaming_delay | -1 无限等查询；≥0 等满即杀查询 | 流复制场景；过大=备库延迟与连锁事故窗口（上文 1h 案例） |
| max_standby_archive_delay | 同上 | 归档恢复场景 |

## 常见错误

| 错误 | 为什么错 | 纠正 |
|---|---|---|
| 看到 conflict with recovery 就调大 delay 一刀切 | 长查询 + Freeze 回放的组合会把"等查询"变成全局禁快照连锁 | 先找长查询与冲突类型；1h 级配置属事故配置 |
| 把备库连不上只当网络/监听问题 | 禁快照时建连需快照访问字典，直接拒绝 | 连锁第一环，配 max_standby 配置与长查询现场核对 |
| 主库 COMMIT 卡只盯主库 | 同步复制把备库"不能应答"灌回主库 | 查备库快照服务状态（本文连锁链） |

## 版本注记

- 基线 openGauss 6.0.0（G100 V3 档）；procarray.cpp:1839-1840 为禁快照双条件锚点，
  standby.cpp:279/183 为冲突解决族锚点，heapam.cpp:8066/8103/8785 为
  latestRemovedXid 写读锚点
- 2210.5 连锁案例为 VastBase 现场实录（内部文档《主备 hot standby 特性思考》）

## 来源

- 并行回放取快照卡住链（2026-12-11 精读 openGauss 6.0.0：procarray.cpp:2117/2139/3080/3200、parallel_recovery/page_redo.cpp:565、txn_redo.cpp:268）

- 内部文档《RecoveryConflict》（2026-01）与《主备 hot standby 特性思考》
  （2026-05，含 2210.5 现场还原与 CSN 修复提案；2026-11-04 用户提供 D:\log\1）
- 源码核实（2026-11-04，openGauss 6.0.0 树）：procarray.cpp:1839-1840（禁快照
  双条件）、standby.cpp:40/43/147/183/279（冲突解决族）、heapam.cpp:8066/8103/8785
  （latestRemovedXid）
- 关联：`wal-replay.md`（回放架构与并行回放——冲突探测的边缘/水平触发差异）、
  `mvcc-visibility.md`（快照可见性公式）、`replication-lag.md`（Apply 段含
  conflict cancel）、`read-write-splitting.md`（驱动层把冲突报错转发主库）、
  `../linux/network.md`（客户端消失三形态——备库长查询来源之一）

## 知识网

本节点的关系与导航路径见 `../KNOWLEDGE-GRAPH.md`（节点 · 边 · 从问题进网）。
