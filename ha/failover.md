# 失败判定与切换（failover/promote）

## 概述

> 服务分类：ha。**初版（2026-10-25，源码先行）**：内核侧 promote 语义与
> 护栏；**失败检测/仲裁归属集群管理组件**（基线源码树不含 CM——判定算法
> 与仲裁参数以部署环境的组件文档为准，这里只讲内核配合面）。

## promote 的内核侧护栏与流程（源码实锚）

- **角色守卫**（postmaster.cpp:9781-9785）：非 STANDBY_MODE 拒绝 promote——
  日志文案三连："Instance can't be promoted in none standby mode" /
  "…in standby cluster" / "…in hadr_main_standby mode"——**promote 前角色
  校验失败看这三条**
- **触发链**：集群组件写 term file + 发信号 → `CheckPromoteSignal`
  （xlog.cpp:18341-18387，**term file 里的 term 号即任期**——CM 选举的
  单调递增任期，防旧主复活抢位）→ PMSIGNAL_PROMOTE_STANDBY（:18379）
  → postmaster :10749 响应
- **promote 本体 = 结束恢复 + 升主**：回放到 WAL 尾 → 写 end-of-recovery
  checkpoint → 切换时间线 → 开放写入。**RTO ≈ 失败检测时延 + promote
  （剩余回放量）**——回放落后越多，切换窗口越大（这是 lag 治理的 ha 价值）
- 级联备库随主 promote 联动（:10261 "promote cascade standby"）

## CM 检测与仲裁（开源 CM 源码实锚，2026-10-25 clone 至 <openGauss-CM-src>）

检测/仲裁参数从"近似"升实锚（组件形态：cm_agent 每机一进程 ↔ cm_server
主备仲裁，仲裁按部署形态分片）：

- **两级心跳**：agent↔cm_server 断链判定 `agent_heartbeat_timeout`（**默认
  8s**，cma_global_params.cpp:179；超时文案 "connection to cm_server %u
  seconds timeout expired" cma_process_messages.cpp:2298）；实例级判定
  `instance_heartbeat_timeout`（**默认 6s**，cms_global_params.cpp:147，
  参数校验范围 ctl_param_check.cpp:82）
- **节点存活判定**：`IsNodeRhbAlive`（cms_arbitrate_cluster.cpp:455-465）——
  心跳计数 > 阈值即判死（DEBUG1 日志带 nodeIdx/心跳值/阈值）——**failover
  检测时延 ≈ 该超时 + 仲裁决策**，RTO 公式的第一项从此有了数字
- **仲裁文件族按形态分片**（分发点 cms_process_messages_clt.cpp:1143-1150，以
  各文件头自述为准；★2026-12-12 更正：旧文把 _psd/_pms 标成"共享存储形态"，
  与源码不符）：
  `datanode_instance_arbitrate_single`（单节点集群）/
  `datanode_instance_arbitrate_for_psd`（**_psd = primary+standby+dummy**，
  单 AZ 主备+dummy 的常规形态）/ `DatanodeInstanceArbitrate`
  （**_pms = one primary multi standby**，多 AZ `g_multi_az_cluster`）/
  cluster / synclist——判读仲裁行为先对形态
- 选主依赖 DCC+DCF（多数派），term file 任期号即与内核 promote 的接缝
  （`split-brain.md`）

## 主库故障后不选主（全库皆备）的闸门（开源 CM 源码实锚，2026-12-12）

场景：主库进程挂了，CM 没把备库升上去，`cm_ctl list` 里全是 Standby。
单 AZ 的"主+备+dummy"走 `datanode_instance_arbitrate_for_psd` 的
"本地备 + 对端 Unknown"分支（cms_arbitrate_datanode_psd.cpp:1398-1432），
**下发 failover 之前每道闸都可能拦住**。逐道对照 cm_server 日志：

| 闸 | 条件（源码） | cm_server 日志关键字 |
|---|---|---|
| 0 仲裁方缺席 | cm_server 自己是备（psd:1084-1088）；cm_server 正在 reload（clt:1125 `!g_inReload`）；备机 cm_agent 连不上 cm_server（备机状态在 cm_server 里不刷新；且 agent 与所有 cm_server 失联超时会被 fence 停本机实例，cma_create_conn_cms.cpp:398-441） | `datanode_arbitrate: cm_server is in standby state`；agent 侧 `agent disconnect from cm_server ... stop instances in this node` |
| 0' 有未完成的 build | 备机还挂着 pending 的 BUILD 命令，整个分支跳过（psd:1398-1399） | — |
| 1 备机不是候选 | 单 AZ：备机 db_state 必须是 **Need Repair**（或 Normal 且 `cma_kill_instance_timeout==1`，或原主假死超限）（psd:406-422）。Building / Starting / Unkown / Manual stopped / Disk damaged / Port used / Build failed 都不算（cma_status_check.cpp:1231-1270）。多 AZ：任一 Standby/Pending 成员状态不合格即终止本轮候选（psd:463-467），UNKNOWN 成员过半直接无候选（psd:508-511） | `unknown status`；多 AZ `db state is not need repair` |
| 2 **dummy 不正常** | 单 AZ 集群里 dummy（组内最后一个成员 `g_dn_replication_num-1`）db_state != Normal（psd:1403-1410）。dummy 节点宕机 / 实例没起来（Starting、Unkown、Manual stopped、Disk damaged、Port used、Build failed）全卡在这——主备+dummy 部署里最典型的"主挂了不切" | **`the dummy instance status is abnormal, so standby(id:%u) instance cannot be promoted.`** |
| 3 延迟未到 | `instance_failover_delay_timeout`（默认 0；配了 N 秒要连续 N 个上报周期通过前两道闸）（psd:1412-1413，cms_common.cpp:600-601，cms_global_params.cpp:1411） | `instance_delay_arbitrate_time_out start/running/end` |
| 4 维护模式 | 升级 / 扩容模式禁用 failover（psd:1418-1419，cms_global_params.cpp:734-737） | `Maintaining cluster: cm server cannot failover dn.` |
| 5 已有人在升 | 组内已有成员带 arbitrateFlag（psd:1416，psd:313-371） | `instance %d is promoting to primary now` / `find instanceId %u is arbitrating now` |

- **命令已发但没升上去**：cm_agent 只是后台执行
  `gs_ctl failover -D <数据目录> -T <term> >> system_call_log 2>&1 &`
  （cma_process_messages.cpp:448-473、506-533），失败只落 system_call_log；
  延迟为 0 时 cm_server 每个上报周期会重发。失败原因看 gs_ctl/内核报错
  （本文件护栏节的三条角色守卫）。
- **"CM 看不到主"不等于真没有主**：若只是主库节点的 cm_agent 与 cm_server
  断联（主库进程还活着、备机仍 Normal），备机不是候选；CM 等
  `agent_fault_timeout`（默认 60s，cms_common.cpp:638）后 kill 主库实例
  （`SendKillForAgentFault`，cms_global_params.cpp:507-528），备机转
  Need Repair 后再 failover。先 `cm_ctl query` 核主库进程，再翻日志。
- 处置见 `cm-cluster-manual-ops.md` 场景 4/5（人工在位点最大的备库 failover）。

## 切换后的旧主处置

旧主在分叉点后可能有本地写入（脑裂窗口产物）：

- **pg_rewind 回退**（bin/pg_rewind 源码实锚：datapagemap/fetch 等）——
  按新主时间线回卷差异块，再作为备库追平；**前提是旧主确实停写且分叉可
  计算**
- 分叉过大/不可回卷 → 重建备库（全量+追平）
- 判定"能不能 rewind"：分叉只发生在 promote 之后旧主的写入；同步复制环境
  分叉量小，异步环境可能大（见 `split-brain.md` 一致性权衡）

## 判读速查

| 现象 | 指向 |
|---|---|
| 主库挂了没切，全是备库 | 本文件"不选主的闸门"：仲裁方在场 → 备机候选资格 → **dummy 状态** → 延迟 → 维护模式 → 命令已发未升 |
| promote 被拒 | 三条角色守卫文案（本文件护栏节）——先核对角色模式 |
| 切换慢 | RTO 构成：检测时延（组件参数）+ 剩余回放量（lag 治理） |
| 旧主追不上/反复断 | 分叉处理：rewind 失败→重建；查 term file 任期 |
| 切换后应用连旧 VIP | VIP 漂移属组件层，内核无感知——组件配置对账 |

## 常见错误

| 错误 | 为什么错 | 纠正 |
|---|---|---|
| promote 当即成功 | 剩余 WAL 还要回放完（RTO 公式） | 切换前看 lag |
| 旧主直接拉起当备库 | 本地分叉写入未回卷 → 追平失败 | rewind 或重建 |
| 检测慢怪数据库 | 检测归集群组件（基线树无 CM） | 组件参数与心跳配置 |

## 版本注记

- 初版 2026-10-25；基线 openGauss 6.0.0；end-of-recovery checkpoint 细节⚓
- **基线近似（2026-10-25 用户校准）**：VastBase 内核与 VastBase CM 源码不可得——内核侧
  以开源 openGauss 为基线，**CM 侧以开源 openGauss CM 为近似源（已 clone
  `<openGauss-CM-src>`，检测/仲裁参数升级为实锚，见上节）**；VastBase 侧差异以实测对账

## 来源

- 基线源码核对（2026-10-25）：postmaster.cpp:9781-9785（角色守卫三文案）、
  :10749（promote 响应）、:10261（级联 promote）、xlog.cpp:18341-18387
  （CheckPromoteSignal/term file 读取与 PMSIGNAL_PROMOTE_STANDBY）、
  bin/pg_rewind（源码存在性：datapagemap.cpp/fetch.cpp）
- 开源 CM 基线 c81b0f6（2026-10-22 clone，`/mnt/d/og-cm-src`），2026-12-12 核对
  "主库故障后不选主"路径：cms_arbitrate_datanode_psd.cpp:313-371
  （check_datanode_arbitrate_status）/:376-524（候选主判定）/:1084-1088
  （cm_server 为备不仲裁）/:1398-1432（备+Unknown 的 failover 分支，含 dummy 闸）；
  cms_global_params.cpp:507-528（SendKillForAgentFault）/:734-737（维护模式禁
  failover）/:1411（延迟计数）；cms_common.cpp:600-601
  （instance_failover_delay_timeout 默认 0）/:638（agent_fault_timeout 默认 60）；
  cm_agent：cma_create_conn_cms.cpp:398-441（与 cm_server 失联的 fence）、
  cma_process_messages.cpp:448-473（failover 命令）、cma_status_check.cpp:1231-1270
  （进程不在时的 db_state）；lib/config/cm_config.cpp:283-288（MasterStandbyDummy
  集群类型）。
- 联动：`replication-lag.md`（RTO 的 lag 项）、`split-brain.md`（分叉与仲裁）

## 知识网

见 `../KNOWLEDGE-GRAPH.md`；切换边：检测（组件）→ promote（内核护栏）→
旧主 rewind（bin 工具）→ 追平（回放）。
