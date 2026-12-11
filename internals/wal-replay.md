# WAL 回放与备库（apply 循环 / 回放冲突 / 并行回放）

## 概述

> 服务分类：ha（核心）、performance（Replication lag 的 Apply 段解释）

## 回放循环（StartupXLOG，xlog.cpp:9250 主循环）

- startup 线程 ReadRecord 逐条读 WAL → **RmgrTable[rmid].rm_redo 分派**到各资源
  管理器重放（Heap/Btree/Transaction/CLog…），页面修改先进缓冲池再按脏页链路落盘
  ——所以备库也有 Pagewriter/双写行为，备库 IO 判读与主库同构
- 回放位点（replay LSN）即 AWR Replication 段 **Apply lag** 的分母端：
  Apply lag = flush − replay，回放吞吐不足的三大来源：**单回放线程串行**
  （recovery_optimization_mask 部分并行项）、**大事务回放**、**回放冲突等待**
- 恢复模型：VastBase 只有 REDO 无 UNDO（ARIES 变体），未提交事务的 XLOG 也会
  回放（差异不影响物理一致性，MVCC 层面由 CSN 可见性兜底）

## 回放冲突（standby.cpp:147-245 ResolveRecoveryConflictWithVirtualXIDs，深读）

- 冲突类型与 snapshot 冲突深链（Vacuum/Freeze/禁快照连锁/参数控制面）已独立成
  `recovery-conflict.md`——判读先查该文件
- 处理：收集冲突 backend → **指数退避等待**（standbyWait_us 从 100ms 起倍增、
  **1s 封顶**）→ 超过 max_standby_streaming_delay（GetStandbyLimitTime）后
  **cancel 备库查询**（"canceling statement due to conflict with recovery"，
  统一取消家族 :6778）
- 等待期间上报 **STATE_STANDBY_READ_RECOVERY_CONFLICT**——又一个"STATUS 类但
  是真等待"（真等待清单再 +1，见 `commit-sync-events.md` 修正条）
- **hot_standby_feedback**：备库回传 xmin 给主库，主库 vacuum 避开→冲突消失但
  主库膨胀风险转移（联动 `replication-slots.md` 的 xmin 反馈/忽略窗）

## 并行回放（XS-DB-79 深读）

**为什么能并行**：XLOG 按产生顺序落 WAL，串行回放=重演主库时序。不相关 XLOG
（不同物理文件）交换顺序不影响最终一致性；有依赖的（同页面、create 后 insert、
事务提交须等本事务全部日志）必须保序。

**架构**：WalRcvWriter 写盘 → Startup 读 XLOG 调 **DispatchRedoRecord**
（xlog.cpp:10547）分发：堆表 XLOG 按文件唯一标识（db oid/ts oid/relfilenode/
flags）hash 取余入 SPSC 队列；事务类日志不分发由 Startup 串行回放；
PageRedoWorker 消费。

**依赖同步封装（redo_item.h:42-43 实证）**：
- `sharewithtrxn`（true=PageRedoWorker 回放它并等 Startup 完成才继续）：如事务
  内建多表后回滚，清无效页由 worker 做、unlink 由 Startup 做，需同步
- `blockbytrxn`（true=Startup 等对应 worker 回放完才推进最大连续 LSN）：
  hash/gin/spgist/gist 索引在 hot standby 下需此处理
- `shareCount`/`refCount`：广播型日志的分发计数与"最后持有者负责释放"

**已知取舍（判读价值）**：索引元组不含事务信息且索引/堆是不同文件——
"先插堆后插索引、先清索引后清堆"的依赖**并行回放并未保证**，备库
IndexOnlyScan 不回表结果可能错；主线已强制回表规避。见到备库 IOS 结果
可疑先想到这条。

**极致 RTO**（更细粒度流水线，原理同并行回放）：XLogReadWorker（优先缓存读）
→ XLogReadManager（decode 成 RedoItem）→ Startupxlog 按 relfilenode 分发 →
ParseRedoRecord（按页粒度拆分）→ PageRedoManager（哈希表按页组织、同页按 LSN
保序）→ PageRedoWorker 批量回放；TrxnManager/TrxnWorker（单线程）处理事务类。
**三约束**：不支持备库读、不支持主备从（replication_type=0）、不支持列存；
与并行回放互斥（同时开 recovery_parse_workers 和 recovery_max_workers 则
并行回放失效）。

**参数**：recovery_max_workers（并行回放 worker，0~20 默认 1）、
recovery_parse_workers（1~16 默认 1）、recovery_redo_workers（每解析线程的
回放 worker，1~8 默认 1）、recovery_parallelism（实际回放线程数查询口）。

**rmid 分流：事务 lane 与页面 lane（源码定论，2026-12-11）**

分发是先按 **rmid 查表**、再由表项决定走哪条 lane 的（不是先看有没有块引用）：

| 环节 | 锚点 |
|---|---|
| 分流表：每资源管理器一项 `{dispatch函数, info 合法区间, rmid, mininfo, maxinfo}` | `parallel_recovery/dispatcher.cpp:177`、`extreme_rto/dispatcher.cpp:182` |
| 查表点：`rmid = XLogRecGetRmid(record)` → `g_dispatchTable[rmid].rm_dispatch(...)` | `parallel_recovery/dispatcher.cpp:639-653` |
| 事务 lane 入队：`DispatchTxnRecord` → `AddTxnRedoItem(g_dispatcher->txnWorker, …)`（单线程，按 WAL 序） | `dispatcher.cpp:740-751`，线程创建 `:334` |
| 事务 lane 实际回放：`ApplyRedoRecord` → `RmgrTable[XLogRecGetRmid(record)].rm_redo(record)` | `txn_redo.cpp:152/209/248` → `multi_redo_api.cpp:396`（rm_redo 调用在 :406） |
| 页面 lane 选 worker：按 **BufferTag(spc/db/rel/fork/block) 哈希**，与 rmid 无关 | `GetWorkerIds dispatcher.cpp:1438`、`GetWorkerId :1472` |

- **走事务 lane 的 rmid**：RM_XACT_ID(:873)、RM_CLOG_ID(:1167，*CLOG_ZEROPAGE 例外→广播*)、
  RM_MULTIXACT_ID、RM_RELMAP_ID(:865)、RM_STANDBY_ID、RM_SLOT_ID、RM_BARRIER_ID、
  RM_HEAP3_ID 的非页变体(:794)、RM_XLOG_ID 的非检查点变体、以及未识别 rmid 的兜底
  DispatchDefaultRecord(:807)。
- **走页面 lane 的 rmid**：RM_HEAP/RM_HEAP2/RM_BTREE/HASH/GIN/GIST/SPGIST/SEQ/SMGR、
  USTORE 族等；页面 lane 内部**不再按 rmid 分池**——所有页面类 rmid 共用 N 个
  PageRedoWorker，只按页哈希。
- **两 lane 的交汇点（判读时容易看错的地方）**：
  1. 会删数据文件的事务（`XactWillRemoveRelFiles`）→ `DispatchSyncTxnRecord(..., ALL_WORKER)`：
     先让全部 PageRedoWorker 伪造无效页，再由事务线程执行（:873-889）；
  2. 库/表空间 DROP → 广播给全部页面 worker，同时给事务线程塞一条 LSN 标记（:996-1004 附近）；
  3. `enable_batch_dispatch` 开时，事务记录另给每个页面 worker 发 LSN 标记（:741-747），
     让页面 worker 的回放 LSN 越过该事务记录；
  4. 页面 worker 里 rmid 只用于语义特判，例如 RM_HEAP2 + XLOG_HEAP2_CLEAN 要等
     standby 快照有效（`page_redo.cpp:565-575`）。
- **极致 RTO 同构**：同一张分流表（`extreme_rto/dispatcher.cpp:182`），事务 lane →
  `DispatchTxnRecord` → `AddTxnRedoItem(trxnLine.managerThd)`（`:969-972`），
  TxnRedoWorker 跑在分发线程里（`extreme_rto/txn_redo.cpp:17-19`）；页面 lane 先由
  解析线程按页拆再入各 page line。
- ★**事务 lane 的反向闸（回答"事务信息会不会先于页面变更回放"）**：不会。
  事务线程应用每条记录前要求 `record->EndRecPtr <= curRead`，而 `curRead` 取所有
  非空闲 PageRedoWorker 的"正在回放"位置的**最小值**（`txn_redo.cpp:296-302` 的
  "Make sure we can replay this record" + `GetReplayingRecPtrFromWorkers
  dispatcher.cpp:1957`；单 worker 的 `GetReplyingRecPtr page_redo.cpp:1033` 取
  `max(已完成末LSN, 当前记录起点LSN)`）。语义是：**该事务记录之前的全部页面记录都已
  在各 worker 上排到/做完**，提交/回滚才被应用。恢复末尾/立即检查点的 forceAll 分支
  则自旋等 worker 追到 dispatchEnd（`txn_redo.cpp:278-295`）。
- 反向不设闸：**页面 lane 可以先于事务 lane 前进**（同一事务的页面变更先落，提交后落）。
  对**普通 DML** 这是设计允许的——页面回放是物理回放、不判可见性，未提交数据的可见性由
  读取时的 xid→clog/CSN 判定；对读端公布的 replay LSN 也取页面 worker 的**最小值**
  （`GetReplayedRecPtrFromWorkers dispatcher.cpp:1973`，且被 dispatchEnd 夹住）。
  ★**例外（2026-12-11 依《主备hot standby特性思考》更正）**：对 **VACUUM/FREEZE 这类清理
  记录**，"页面先行"不安全——并行回放**无法保证 VACUUM XLog 在 Xv 的 COMMIT XLog 之后回放**，
  而回放期冲突判定依赖"能看见死元组的事务都已回放完成"。所以只对普通 DML 成立，
  不可推广到清理类记录（详见 `../internals/recovery-conflict.md` 的并行回放节）。
- **判读价值**：事务 lane 恒为单线程 ⇒ 大事务/提交密集形态下备库回放吞吐不随
  recovery_max_workers 线性扩展；页面 lane 才是并行度的来源。见到"加 worker 不见快"
  先看该窗口 WAL 是否以 rmgr=XACT/CLOG 为主。

## AWR 判读映射

| 现象 | 机制解释 |
|---|---|
| Apply lag 大 | 回放吞吐：单线程串行/大事务/冲突等待三选一（结合备库 CPU 与冲突日志） |
| 备库查询被 recovery conflict cancel | delay 预算不足或 hot_standby_feedback 未开（深链查 recovery-conflict.md） |
| 备库也有刷脏 IO | 回放写缓冲池，同主库链路 |
| 备库回放宕库风险 | recovery_optimization_mask 地雷（标准表两次收紧，见 admin 基线） |
| 备库 IndexOnlyScan 结果可疑 | 并行回放不保证堆/索引依赖，强制回表规避（本文） |

## 常见错误

| 错误 | 为什么错 | 纠正 |
|---|---|---|
| 极致 RTO 当"更强的并行回放"随便叠开 | 与并行回放互斥；不支持备读/主备从/列存 | 按三约束先核对形态 |
| 备库数据问题先怀疑网络 | 并行回放有已知依赖取舍（IOS） | 排除表先核对回放形态与版本 |

## 版本注记 / 来源

- 基线 openGauss 6.0.0（G100 V3 Build 8）；rm_redo 分派锚点（xlog.cpp RmgrTable）
- 源码精读（2026-10-25）：standby.cpp:147-245（指数退避+超时 cancel）、
  ResolveRecoveryConflictWithSnapshot :279；回放主循环 StartupXLOG :9250〔锚点〕
- rmid 分流表与两 lane 锚点（2026-12-11 精读 openGauss 6.0.0：parallel_recovery/dispatcher.cpp:177/639/740、txn_redo.cpp、multi_redo_api.cpp:396、page_redo.cpp:569；extreme_rto 同构）
- 并行回放/极致 RTO（2026-11-04 入库）：内部文档《XS-DB-79 数据恢复过程》
  （依赖性分析/sharewithtrxn）+《第9课：高可用原理（一）》（极致 RTO 管线与
  参数约束）；源码核实 redo_item.h:42-43、DispatchRedoRecord xlog.cpp:10547

## 知识网

本节点的关系与导航路径见 `../KNOWLEDGE-GRAPH.md`（节点 · 边 · 从问题进网）。
