# 知识网覆盖度账本（v1 完整版，2026-10-25）

> v1 收口标准：**◻ 空白清零**——每项要么 ✅深（函数体读完）要么 ⚓锚点（触发点/
> 结构实证 + 精确线索）。⚓ 项遇到实战问题按循环升级为 ✅。状态变更随手更新本表。
> ⛔禁入：cstore、ustore、段页式、nvm、线程池。

## 存储与执行层

| 主题 | 状态 | 文件 |
|---|---|---|
| BufferAlloc 全流程 | ✅深 | buffer-manager.md |
| 缓冲哈希表内部 | ⚓ buf_table.cpp:86（dynahash 共享表） | buffer-manager.md |
| clock sweep 后半 / pin-refcount | ✅深（ClockSweepTick 原子推进/候选链 usage 老化/备库 fraction/全池无页升级路径；候选链双计数器无视图出口=负向定论） | buffer-manager.md |
| 行锁协议 / LWLock / 死锁（软硬边递归） | ✅深 | core-events §4、locks.md |
| WAL 组插入 / XLogWrite 群提交 / 提交同步 | ✅深 | locks.md、commit-sync-events.md |
| WAL fsync 各模式 | ✅深（get_sync_bit/O_DIRECT 条件/显式 fsync 分派/例外路径） | commit-sync-events.md |
| checkpoint 生命周期 / pagewriter behind | ✅深 | flush-checkpoint.md |
| 双写 | ✅深 | core-events §5 |
| 算子内存 / tuplesort | ✅深 | operator-memory.md |
| hash join nbatch 加倍 | ✅深（nodeHash.cpp:994-1140：倍增+全量重分布自搬运代价） | operator-memory.md |
| MemoryContext 记账 / 53200 拦截点 | ⚓ 两层语义✅；拦截函数未定位 | operator-memory.md §7 |
| MVCC 可见性（CSN） | ✅深 | mvcc-visibility.md |
| ProcArray 快照共享获取 | ✅深（procarray.cpp:2018-2400：共享锁/CSN/备库等回放/组获取/清理边界） | locks.md 深读注 |
| DataFileRead / BufFile | ✅（含 cfs 排除分支注） | core-events §2/§3 |

## 查询处理层

| 主题 | 状态 | 文件 |
|---|---|---|
| 管线骨架（parse→rewrite→plan→exec） | ✅入口/算子级（planner:380→standard_planner:530→make_one_rel allpaths:186；exec 段算子级=executor-operators；parse 段判读价值低不展开） | query-pipeline.md + executor-operators.md |
| 执行器算子（NL/MA/AGG/Window/Material） | ✅深（NESTLOOP_PARAM 执行本体/MJ 状态机/Agg 四策略+配额接线/Window 三向游标/Material tuplestore 配额；SMP/向量化 2026-11-05 结构级实锚，深读待专项） | executor-operators.md |
| rewrite_rule/sql_beta_feature 位表 | ✅表级；消费点：LAZY_AGG→planner.cpp、MAGIC_SET→subselect.cpp、PARTIAL_PUSH→pgxcplan_single.cpp；余位⚓ | query-rewrite.md |
| PBE 计划缓存 | ✅深（14 级瀑布；11-03 补：10 参数全景/集中式 pbe_optimization 无条件退化/batch bind 强制开/C/G 观测配方 client_min_messages=debug2/plan_cache_type_validation；自适应分岔另立专篇） | query-plan-cache.md |
| 自适应计划选择（gplanmgr/PMGR） | ✅深（11-03 新立：五步框架/CachedPlanInfo 结构/CI 学习/淘汰赛/启用七闸/Choose_adaptive_gplan hint；env-T 全生命周期实测） | adaptive-plan-mgr.md |
| 统计→选择率 | ✅深；采样：块=Algorithm S、行=蓄水池替换、MCV 阈值+等频直方图构建全深（2026-10-25 二次） | stats-to-cost.md |
| plan 生成（枚举/DP/geqo/参数化） | ✅深（2026-11-05 references 05 补齐：add_path 四维竞争/FUZZY 因子/geqo 全链/索引路径生成） | query-pipeline.md + sql/references/05 |
| opfusion / 向量化 / SMP | opfusion ✅深（11-03 成专篇）；**SMP ✅深（2026-11-15 成篇 smp-stream-parallel：Streaming 计划判读/子计划禁并行 planner.cpp:3202/STATE_STREAM 四态/配额×dop 账/六步排查链；线程全生命周期维持⚓）**；向量化结构级已锚深读待专项 | internals/opfusion.md + executor-operators.md + smp-stream-parallel.md |
| 代价模型/SQLHC 分析/查询转换深潜 | ✅已并入（原独立技能 8 文件迁至 sql/：deep 56KB+sqlhc×3+usage+quickref+references 深潜系列；2026-10-26 用户令"完全并入删源"） | sql/optimizer-deep.md 等 6 件 |
| 分区表（目录模型/裁剪/路由/GPI/EXCHANGE/统计/超多分区代价） | ✅深（2026-11-15 成篇：pg_partition 目录模型+裁剪五失效形态+interval 自动扩=插入造 DDL partrouting.cpp:102+默认索引 GLOBAL guc.cpp:4934+EXCHANGE 锁面 tablecmds.cpp:28050+分区统计在 pg_partition；⚓=VastBase 侧 default_index_kind 默认值/EXCHANGE 语法待实测对账） | internals/partition-table.md |
| SQL PATCH 计划固化/语句拦截 | ✅深（2026-11-15 成篇：gs_sql_patch 目录(OID 9050)+unique_sql_id 锚定 hint 注入 sqlpatch.cpp:54-57+ABORT 补丁备库拒建 :175；204 实测 dbe_sql_util 六函数全开） | sql/sql-patch.md |

## 运维域

| 主题 | 状态 | 文件 |
|---|---|---|
| 报错家族 / 取消家族 | ✅ | error-fatal-mechanics.md |
| BACKTRACELOG / 堆栈解读 | ✅（errfinish 闸门+GUC 默认值+force 标志死代码实证；relation_open 三路径判例入 stack-reading） | error-fatal-mechanics.md、troubleshooting/stack-reading.md |
| autovacuum（触发/让路/限流） | ✅深；cost 限流比例睡眠已深、表级跳过=权限族文案实锚；锁不可得跳过文案⚓ | autovacuum.md |
| 复制槽 | ✅深 | replication-slots.md |
| WAL 回放 / 备库 / 回放冲突 | ✅深（并行回放/极致 RTO 已并入：依赖封装 redo_item.h:42-43 实锚、IOS 取舍、极致 RTO 三约束） | wal-replay.md |
| 备库回放冲突与 hot standby 快照 | ✅深（2026-11-04 内部文档双篇合流+源码核实：五分类/Vacuum+Freeze 双链/64bit XID 页级冻结/禁快照双条件 procarray.cpp:1839 实锚/2210.5 连锁案例/CSN 修复提案） | internals/recovery-conflict.md |
| 双写机制（DW 文件/truncate/恢复） | ✅深（2026-11-04 内部文档+源码核实 double_write.cpp 全锚；PR 6671 truncate 竞态/single 恢复无版本校验取舍入档；⚓段页式区） | internals/double-write.md |
| MergeJoin 估价风险 | ✅深（NOW 快照扫索引+ProcArrayLock 争用两实战形态；309 快照改型版本演进；costsize/selfuncs 锚） | internals/mergejoin-cost-estimation-risk.md |
| 词法/语法解析（scan.l/gram.y） | ✅文档级（XS-DB-64 入库：移进规约/冲突排查配方 bison -v；OG 路径差异记录；深入判读价值有限维持骨架级） | internals/query-pipeline.md |
| 连接生命周期（postmaster/准入闸/认证/会话初始化） | ✅深（CAC_TOOMANY/OOM 拒绝文案、盐预生成、每连接一线程、启动包/SSL 重入；ClientAuthentication auth.cpp:350 结构；★2026-11-05 结论修正：authentication_timeout **存在**（guc_security.cpp:439，默认 60s，执行点 postinit.cpp:301）——旧"无此 GUC"负向系六分表漏检（只查了 guc.cpp）；37 项 timeout 类 GUC 穷查无一作用于建连/认证/SSL 层；compat_oracle_txn_control 只读 SELECT 事务+ODBC 驱动默认差异【VastBase 定制 GUC 开源基线无】） | internals/connection-lifecycle.md |
| 主备延迟诊断（lag 三段分解） | ✅初版（操作层合成，机制底座=internals 三文件+linux 两文件） | ha/replication-lag.md |
| 流复制架构/切换/脑裂 | ✅初版源码先行（四位点/term 任期/most_available_sync 窗口/DCF 目录实锚；recovery_target 通道⚓；**VastBase 内核+CM 源码不可得→开源 OG 内核+CM 近似基线** gitee.com/opengauss/CM；同步语义表/级联/延迟回放/build 约束/vb_ctl query 已并入 replication-architecture） | ha/ 三件 |
| HAS+DCS 高可用组件 | ✅文档级（第11课课件入库：四模块/选举/pause/DCS 故障两形态；待实测对账⚓） | ha/has-dcs-architecture.md |
| CM 集群人工处理清单 | ✅操作级（13 场景手册，含工单依据；工单号发布脱敏） | ha/cm-cluster-manual-ops.md |
| 读写分离（Hydra-JDBC） | ✅文档级（转发规则/切换感知/冲突报错转发；内容源为内部课件标注"严禁外传"——**2026-11-15 已出仓**：git rm --cached+gitignore 正确路径 ha/（11-05 首次出仓因 gitignore 错写 troubleshooting/ 路径静默失败），留盘本地+路由行加注） | ha/read-write-splitting.md（本地，不入公仓） |
| Page LSN 报错分析法 | ✅方法论级（双链回溯分叉定责+hash 索引实战范式） | troubleshooting/page-lsn-mismatch.md |
| 已知崩溃案例索引 | ✅索引级（55 条判例速查；含内网 TAPD 链接——公仓发布前整文件排除⚓） | troubleshooting/crash-case-index.md |
| 内部资料批次入库（D:\log\1 + D:\二线团队） | ✅2026-11-04 完成（14 份原件入 workspace/inbox/dlog1_20261104；9 新文件+5 扩展；核心断言逐条源码核实，文档↔源码差异记录在案：gplan_is_fqs 前置/compat GUC 定制/解析器路径） | 本行+workspace/inbox |
| 标准化参数基线 + 自动对照 | ✅ | admin/g100-standard-params.md + extract.py |
| 现场救火五件套（阻塞/连接/启动/崩溃/资源） | ✅操作级（机制引用 internals/linux 不复制；pid 锁文件/端口绑定/PANIC 分派/max_files_per_process 均源码锚点） | troubleshooting/*.md |
| B-Tree 索引机制（分裂点/最右路径/dedup/两段式删页/HOT） | ✅深（findsplitloc 空间平衡+goodenough；HOT 判定函数名⚓；contrib 无 pgstattuple 负向定论→密度法判读） | internals/index-btree.md |
| fd 三层闸与 VFD 预算 | ✅深（2026-10-30 master 树：rlimit/VFD/AllocateDesc 三层；★生效链=set_max_safe_fds 唯一调用点 PostmasterMain→**线程创建时 save/restore_backend_variables 快照继承到全部线程**（首版误判"恒 32"经用户复核推翻，32=骨架初值被覆盖）；SharedFileId 第二生效面；nfile 账本 LSC 线程私有/否则会话级；超限三命运；⚓=6.0.0 正式树行号对齐） | internals/fd-vfd-budget.md |
| Heap 元组取属性语义 | ✅深（2026-10-30 master 树：heap_slot_getattr 六分支=系统列/deform 缓存/超 tupdesc NULL/PGXC datarow/dropped NULL/短元组 attinitdefval 默认值；工具同构义务入篇；⚓=正式树行号对齐） | internals/heap-tuple-attr.md |
| checkpoint 生命周期 | ✅深（域重建时已深+今日二次：三道闸/倒退 PANIC/空闲跳过/触发面/KeepLogSeg redo 界；SKILL 路由陈旧"待补"标注已修） | internals/flush-checkpoint.md |
| 会话视图/备库口径（记忆遗产固化） | ✅固化（n_physical_read≡逻辑读/time 语句末刷/会话退出即清/sid join/备库 LAS 恒 0/gs_asp 冻结/statio 归属——多环境既往实测） | performance/metrics.md |
| 备份/PITR | ✅初版机制件（RestoreArchivedFile/时间线/回放同源；recovery_target GUC 通道⚓；策略/轮转件待案例）+ **演练件已落地**（2026-11-15 生产测试机全流程：backup-restore-drill.md，13 失败形态+PITR 边界定论+限速结论修正；archive off=--time 结构性不可用实证） | backup-recovery/pitr-mechanism.md + backup-restore-drill.md |
| 案例库（MOS 式判例层） | ✅框架落地（cases/ 三件套：README 规范+INDEX 目录+首例 env-A-ENOSPC；check_graph 对 cases 特殊登记规则）；回填源=报告样本/历史战役/VastBase 文档已知问题/OG tracker | cases/ |
| 已知问题清单（已知 bug 对照） | ◻ 待补——**VastBase 官方文档为主**（docs.vastdata.com.cn 各版已知问题，2026-10-25 用户令：OG docs 不拉）；OG gitee tracker 仅近似参考：API 端点已验证可用但匿名限流（issues?state=all&per_page=100 分页+过滤 6.0，2026-10-25 全量拉取未成，配方在此） | — |

## OS 层（linux/，2026-10-25 立）

| 主题 | 状态 | 文件 |
|---|---|---|
| CPU 层（loadavg/softirq 预算/iowait 记账/切换/EEVDF/PSI） | ✅深（loadavg.c/softirq.c/core.c/stat.c 全核；EEVDF/PSI 锚点） | linux/cpu.md |
| ★四域诊断树（跨层联判入口） | ✅路由级（2026-11-03 立，st=70% 案沉淀：五列基线→A~G 支/CPU↔Network 五通路/组合拳指纹；只路由不复制，阈值全部引自四域文件） | linux/os-triage.md |
| 内存层（水位/kswapd/swappiness 比例模型/OOM 全链路/workingset/THP） | ✅深；THP 惯例注记、memcg swappiness=v1 专属实锚、vm.rst 未引；2026-11-23 补 tmpfs 多实例节（独立配额/同一物理池/SysV=shmall·POSIX=挂载 size，shmem.c 行级）+ **显式大页节**（hugetlb 预留制 vs THP 两套账，meminfo.c/hugetlb.c 行级；VastBase enable_huge_pages/huge_page_size=sysv_shmem.cpp:82 实锚——全清单对账发现的缺口）+ **shmem swap 语义节**（默认可换出 shmem_writeout:1594；三道闸 SHMEM_F_LOCKED/tmpfs noswap 挂载项/无 swap 设备→钉死；hugetlb 从不换；PG 主段=SysV 可换） | linux/memory.md |
| 页缓存核心机制（address_space/XArray/folio/LRU/a_ops/截断） | ✅深（2026-11-20 立，7.1-rc4 行级 10 文件精读；DBA 判读速查+双缓存互动） | linux/page-cache.md |
| XFS 机制与删除恢复（AG/FSBNO 编码/删除三阶段/五级路径） | ✅深（2026-11-23 立，收割 vbdul 战役+xfs-recovery skill 全量；156 真机/204 实测锚；★free-scan 级未真机实测挂账在案） | linux/xfs.md |
| ext4 机制与删除恢复（位图/删除即清 extent/正道=free 扫描/JBD2） | ✅深（2026-11-23 立，收割 vbdul 战役 memory 定案：300 行端到端/odd-align/位图完整性对账法） | linux/ext4.md |
| IO 层（page-writeback 四闸门/readahead/iostat 口径/ext4 默认） | ✅深；★blk-mq 行级+★现代 SSD/NVMe 判读域（2026-11-19 用户令"HDD 那一套不适用"：调度器默认由队列拓扑定 NVMe=none/await 三档/SLC cliff 尾刺判读/PLP 与 VWC 源码位/smart-log 六字段判读表/rot=固件申报不可信 core.c:1681/温度降速/TRIM-WAF；NVMe 驱动 core.c+nvme.h 行级）；blk-mq 四文件行级；wbt/iomap 锚点 | linux/io-storage.md |
| ★cgroup 层（cpu.max/CFS bandwidth/cpuset/pids/memory.high·max/io.max×wbt 分层） | ✅深（2026-11-19 立，7.1-rc4 行级精读 12 文件：throttle/period_timer/distribute 全链、cpu.stat 双 show 本组vs子孙陷阱、high 罚睡 vs max OOM 分叉、pids 逐级 charge、blk-throttle+rq_qos hook 次序；对接 AWR Cgroup 章/OOM 四型/wbt 案） | linux/cgroup.md |
| 网络层（收包预算/两级连接队列/syncookies/TIME_WAIT/retries2/conntrack/关闭链路/客户端消失三形态） | ✅深；keepalive 默认 7200s·9·75s 实锚、conntrack 文案实锚、reqsk 回调名实锚；**2026-11-17 全锚 v7.1-rc4 复核**（8 命中/2 更正：mib 定义=snmp.h:196-197、early_drop=:1463） | linux/network.md |
| 交换机侧（VRP 日志族全表/端口健康/表项/四条 SOP） | ⚓锚点级→内容扩充（2026-11-19 用户令全量写：日志族实拍三族+工程口径七族(ERROR-DOWN 六原因码/link-flap/STP TC/MAC 漂移/eth-trunk/堆叠 VRRP/环境)/DOM 错包分诊/性能容量/闪断·丢包·断连风暴·环路四 SOP；实拍三族锚不变，扩充部分标工程口径待实拍升锚） | linux/switch-side-logs.md |
| 全链路诊断（主动探测/网卡 ethtool 五族/DOM 光模块/端口计数器/双端抓包 SEQ 对账） | ⚓锚点级（2026-11-17 立；同日 **五族已落具体驱动**：igb/ixgbe/i40e/virtio/vmxnet3 计数器表+v7.1-rc4 行级精读；GSO 伪象/PMTUD 黑洞/DNS 5s 三个源码闭环锚；DOM=框架定论+经验带推断；VRP 命令名推断级——升级材料=华为手册章节+实机 display transceiver 输出） | linux/net-diag-fullchain.md |
| 中间层诊断（bonding/LACP 极化/STP/MAC 漂移/堆叠、VRRP/rp_filter/PMTUD 黑洞、idle 掐断/NAT/LB/DNS、迁移 stun/virtio/云限速） | ⚓锚点级（2026-11-17 立；bonding 三函数+rp_filter 已升 **v7.1-rc4 行级精读**（文件级镜像 /home/xiang/kernel-src/linux-7.1-rc4-mirror，bond_hw_addr_swap :928=切换断流机制闭环锚）；glibc resolver/VRP 侧/中间设备仍推断级或工程定论；专线/跨机房层无环境未收） | linux/net-midpath.md |
| 动态追踪（ftrace/perf/eBPF-BCC/火焰图） | ✅入口锚点级（perf_event_open/ptrace/tracefs/探针注册定位） | linux/tracing-tools.md |

## 欠账速查（⚓→✅ 的升级线索）

六笔主欠账 + 七笔边角锚点 2026-10-25 全部收口（含两个**负向定论**：
候选链双计数器无视图出口——其中"基线无认证超时 GUC"已于 2026-11-05 修正为存在，见连接生命周期行）。原列小锚（autovacuum 文案/AuthenticationTimeout/cgroup v2）已于 2026-11-05
全部收口（见缺口盘点节），本节无挂账

## 存量审计挂账（2026-11-05 全量 77 文件四路审计，P1 已修 19 项，遗留如下）

- [x] 案例反向锚点 ×9（env-C×7/envD/env-odbc）——2026-11-05 补
- [x] Optimizer 九篇 500 行截断——**2026-11-05 重写完成**（7cf2180）：剥行号还原
      Markdown，01 补齐目录承诺四节、02-09 断尾收口，4500→6435 行，三组写作
      agent 源码实读交付，验收四关过；原注记（Obsidian 母本同 500 行/gitee 404、
      全量件从未存在）作为不恢复原文的依据存档
- [x] sql 六文件「来源」「版本注记」补齐；sqlhc "225s→0.45s" 断言降格为教学示例（出处不可考，撤锚——2026-11-05 用户令）
- [x] sqlhc-integration 版本记法统一 V3.0.9（PSU1）
- [x] cases 命名：envC→env-C；env-odbc 保留（代号位作主题描述符，特例）
- [x] cpu.md 判读速查标题；os-triage/file-descriptors 常见错误；flush-checkpoint 分立
- [x] read-write-splitting 内部课件出仓（gitignore+留盘+路由行加注）；
      ★2026-11-15 补真执行——原批 gitignore 路径错（troubleshooting/ vs
      实际 ha/）+缺 git rm --cached，文件一直在公仓；本次 git rm+改路径闭合
- [x] OOM B 型口径定稿（vb_tool 实采 cgroup v2）；[x] env-E VmPTE 总量确认 ≈5GB
      （现场实查 2026-11-05）；[ ] 成分拆解仍开（pmap 占比→定大页 vs
      archive_dest/posix_spawn 优先级）

## 领域全清单对账（2026-11-23 用户令：按机制链枚举全集，防"想到什么补什么"）

枚举方法：每类沿机制链列全节点对已有文件；缺口四档——✅本轮补 / ⚓可源码补
（升级材料在注释）/ ◻缺指定材料（明说不硬答）/ ⛔撤项（附理由，沿 2026-11-05
先例：凑数立账即 AI 腔）。

### 存储与执行层（internals/ 24 文件）
- ⚓ **TOAST 机制与判读**（大字段压缩/膨胀/外指针；二进制解析在 parse-page-tuple
  skill，运维判读侧缺；材料=内核 tuptoaster.cpp）
- ⚓ **两阶段提交 2PC**（prepared 事务；判据已有锚 pid IS NULL+vxid -1/xid，
  机制件缺；材料=两阶段路径源码）
- ⚓ **逻辑复制/逻辑解码**（物理复制三件已深，逻辑侧零覆盖；材料=解码源码+实测环境）
- ⛔ WAL 物理记录格式专篇——判读价值已由 vbdul pg_logminer 承载，域内再立=重复家

### 查询处理层（sql/ + internals 查询件）
- ⚓ **Hint 体系**（plan hint 全集与不生效排查；SQL PATCH 是固化出口，hint 本体
  判读缺；材料=OG hint 源码/文档）
- ⛔ 游标/CTE 专篇——executor-operators 已含，独立成件凑数

### 运维域（troubleshooting/ha/backup-recovery/performance）
- ⚓ **审计日志**（GUC 族/开关/报表判读；材料=OG 审计模块源码）
- ⚓ **权限模型/三权分立**（初始用户/三角色/继承；权限报错分诊高频；材料=acl 源码）
- ⚓ **升级/补丁流程**（材料=VastBase 官方升级文档，**需用户指定**）
- ⚓ **LVM 机制与快照**（vbdul LVM 字典战役可回灌运维侧：VG/LV/PE/快照备份面）
- ◻ 已知问题清单（沿账：docs.vastdata 爬梳，需浏览器抓取方式）

### OS 层（linux/ 13 文件）
- ✅ **显式大页（hugetlb）**——2026-11-23 本轮补入 memory.md（THP 有/hugetlb 无，
  对账发现；kernel 行级+OG enable_huge_pages 实锚）
- ⚓ **时钟/时间同步**（NTP/chronyd/跳变对 HA 复制与认证的影响；锚=156 钟慢案）
- ⛔ swap 专篇——水位/swappiness/OOM/tmpfs 节已闭环，独立成件凑数
- ⛔ systemd/boot 流程——与库诊断无机制链

### admin/migrations/tools（规划中三目录）
- migrations：**材料未指定不启动**（知识缺口处置铁律）
- tools：vb_tool 有独立手册且用户令"格式变更不立账"，维持规划中
- admin：参数基线+版本谱系足够；升级/审计归运维域挂账项

## 性能优化缺口盘点（2026-11-05 用户问"还缺什么"，全量对账后立账）

机制层四域已厚；缺口集中在**操作决策层/外部数据源/对比方法论**三类：

- [ ] **已知问题清单**（◻ 沿账）——VastBase 官方文档已知问题爬梳（JS 渲染站，
      需浏览器方式抓取）；现场"是不是已知 bug"高频，价值最高
- ~~容量规划与基线方法论~~——**2026-11-05 二轮撤项**（用户追问关系后自审）：
      域内锚仅 check-inventory 一句"容量余量判读"，"何时扩容"属容量管理文体
      非性能诊断域，独立成件=凑数；容量余量判读留在报告分析层即可
- ~~统计策略件/索引决策件/A-B 对比/批量加载~~——**2026-11-05 撤项**（用户
      点名"这是性能优化？？"）：前两者属常规运维手册且机制件已覆盖域内该有
      部分；A/B diff 是 vb_tool 工具功能不是知识件；批量加载是负载调优指南，
      与"从 AWR/日志诊断现场问题"的域定位不同文体——凑数立账即 AI 腔，戒
- [x] **备份窗口性能**——2026-11-05 成篇 backup-window-performance.md（四形态
      +archive_dest 不 fork 回避+posix_spawn 根治线；附带修正：pg_probackup
      源码在基线树内且无限速参数=负向定论）
- [x] 小锚七笔 2026-11-05 全数收口：向量化/SMP 升结构级实锚（VectorEngine
  分发表+Stream 启动链）/MemoryContext 拦截四层链/HOT=HeapSatisfiesHOTUpdate/
  锁不可得双文案/authentication_timeout 修正为存在（旧负向=六分表漏检）/
  cgroup v2 swappiness 终局（v2 无 per-memcg 旋钮恒全局）/fd-vfd 20 处+
  heap-tuple 10+1 处行号对齐 6.0.0 树

## 源码锚真实性审计（2026-11-30 用户令"自查哪些知识没经源码仔细分析"，机械化全库扫描）

方法：全库 md 抽取 `file.cpp:行号` 锚 → 对本机四棵树（openGauss 6.0.0 嵌套真树/
kernel 7.1-rc4 镜像/version-variants/glibc-mirror/PG11）逐条核行号有效性；
零锚文件查「来源」节证据类别。

结论：**锚可核 901 / 引用未镜像文件 86 / 真可疑 14**——openGauss 侧机制层
（internals/ 全部+linux/ 核心）行级锚 100% 有效，无伪造；14 个可疑=内核镜像
只存节选（signal.c 本地 396 行节选 vs 真文件 3900 行）写时经 plain 拉取核对、
本地不可二次复验。

- [x] **档案系列源码对账战役（2026-11-30 完成主体，7 批并行对账）**：
      Optimizer 01~11 + Oracle 迁移 6 + PG13/14/16 + PushPred 共 21 篇逐项
      对账完毕——共核 400+ 条断言、修正 110+ 处，行级锚全量补齐；横幅
      全部改写为真实对账结果。病灶三型（跨篇共性）：①按 PG 旧版脑补
      openGauss（虚构函数/结构体/PG GUC 名，如 Path 6 字段/proparallel
      体系/9 个 SMP GUC 仅 query_dop 真实）；②教学模型冒充源码节选
      （EState/整套并行模型，且引文取自调试编译分支）；③数字断言未核
      （ANALYZE 采样 30 实为 300 量级错）。**22/22 全清**：Elimination 篇
      已补对账（核 7/修 2），其 fkey_join_elimination/order_by_elimination
      待锚经真机差集表闭锚。终局全库锚审计：锚可核 1583（战役前 901，
      +682）/未镜像文件引用 92/可疑 1（network.md ethtool.c v3.10 锚，
      写时已注明经 git.kernel.org 核对，属镜像外版本核销，维持原标注）；
      "未对账"横幅清零
      **真机双证修正（2026-11-30，204 vb309 Build 9）**：rewrite_rule 全集
      23 值（基线 13+定制 10，含 naaj_optimizer/use_concat 等）已入
      internals/query-rewrite.md 差集表；pushprednormal 两侧皆非法；PG14
      Parallel Append 篇按基线判"不支持"被真机反转（GUC 存在默认 on），
      EXPLAIN 实测定论=无 PG 式节点、多分区并行由 SMP+PartIterator
      承载（四分区 100 万行实测留痕）；NAAJ/迁移指南两篇 ⚓ 全部回填
- [x] **内核侧 14 锚复验完成（2026-11-30）**：signal.c:721/728/734/904、
      sched.h:2737-2741/2978/2981/2983 逐条对 v7.1-rc4 全文复验通过，语义
      全部一致；signal.c/sched.h 全文已入本地镜像（此后本地可核）；两文件
      版本注记已补复验记录。network.md ethtool.c v3.10 锚写时已注明经
      git.kernel.org 拉取核对，维持原标注
- [ ] **performance 内核结论补行级锚**：metrics/awr-principles/bottleneck-patterns
      内核级结论现为函数名级锚（postgres.cpp 计时边界等），补 6.0.0 树行号
- [x] ext4.md 引用已失效的 /home/xiang/linux-master 镜像路径——已改
      kernel-src 文件级镜像口径（2026-11-30）
