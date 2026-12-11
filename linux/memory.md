# Linux 内存层（水位线 / kswapd / swappiness / OOM 全链路）

## 概述

> 服务分类：linux（本分支）、performance（AWR OS 段内存/free 判读）、
> troubleshooting（pswpout、OOM kill 现场）。数据库是最大的匿名页+页缓存
> 消费者，OS 内存层的每一次回收/换出/OOM 都直接打在库上。

## free 口径：只有 MemAvailable 值得看

- `free` 的 `free` 列含 ZONE_NORMAL 低位保留，**不可用**；判据列是
  **MemAvailable**（fs/proc/meminfo.c:56-62 ← `si_mem_available()` 内核估算：
  低水位之下的内存不算可用——**它是估算值不是精确余量**）
- buff/cache 含 **SReclaimable**（可回收 slab，meminfo.c:108-109）：dentry/
  inode 缓存等（见 `io-storage.md`），内存紧张时能让出来，但让的过程有成本
- swap used ≠ 坏事（历史换出未换入也算 used）；**看的是速率**：`vmstat 1`
  的 si/so 列（换入/换出页/秒），持续 >0 才是活跃换页

## 水位线：分配路径的三道闸

- 三道水位（include/linux/mmzone.h:796-799）：**WMARK_MIN / LOW / HIGH**
- 驱动水位的旋钮 `vm.min_free_kbytes`（mm/page_alloc.c:268 默认起点 1024KB；
  变更后 `setup_per_zone_wmarks` 重排三道水位 :6441）
- 分配路径行为：
  - 自由区 > HIGH：直接分配
  - LOW < 自由区 ≤ HIGH：分配继续，**同时唤醒 kswapd 后台回收**
  - ≤ LOW：**分配者自己进直接回收（同步！）**——`ps` 可见 D 状态、卡顿尖峰
    的常见来源；MIN 之下还伴随更激进的回收乃至 OOM
- **DB 判读**：突发大分配（sort/hash 之外的 brk 大段、备份进程）触发直接
  回收时，所有进程的分配都会卡——AWR 上表现为无等待事件的 latency 尖峰；
  处置 = 提高 min_free_kbytes 垫高缓冲（`parameters.md` 组 5）

## kswapd 与回收

- 内核线程 **kswapd%d**（mm/vmscan.c:7638；主函数 kswapd :7438，每 NUMA 节点
  一个），核心 `balance_pgdat`（:7108）在 LOW 唤醒后一直回收到 HIGH 才睡
- 回收对象双 LRU：**匿名页（anon，可换出到 swap）与文件页（file，可丢弃/
  回写）**；比例由 swappiness 权重 + 各自 refault 代价动态决定（下节）
- **Shmem 计入 Cached（meminfo.c:46-48 源码定论）**：
  `Cached = NR_FILE_PAGES − SwapCached − Buffers`——tmpfs/共享内存页住在
  文件 LRU 上（NR_FILE_PAGES 含它）且不在减项里，所以 **meminfo 的 Cached
  天然含 Shmem**；Shmem 行本身 = `i.sharedram`（:105）。判读后果：
  **"Cached 高=可回收"在 Shmem 大的机器上会高估**——shmem 页不能像普通
  页缓存那样直接丢弃重生，只能换出或显式释放；估可用内存看 MemAvailable
  （si_mem_available 的口径含 shmem 修正），别拿 Cached−Shmem 自己减。
  DB 关联：数据库共享内存段（/dev/shm 类）落在 Shmem，也就被 Cached 重复
  展示——AWR 判读时 Shmem 行大属正常形态，不是页缓存膨胀
- kswapd 吃 CPU（单线程回收）= 内存压力的形态之一，别只盯 IO 看

## swappiness：代价加权比例，不是硬开关

mm/vmscan.c 深读（:2388-2420 get_scan_count）：

```
ap = swappiness           × (total_cost+1) / (anon_cost+1)
fp = (MAX_SWAPPINESS − swappiness) × (total_cost+1) / (file_cost+1)
```

- **语义**：ap/fp 是两条 LRU 的扫描压力配比，**还乘着各自的回收代价**
  （refault 率、换入 vs 重读 IO 代价）；源码注释原话："at least a third of
  the pressure is applied, before swappiness"——**两条链都保底有压力，任何
  swappiness 值都不会把一条链压成 0**
- 默认 **60**（vmscan.c:201 `vm_swappiness = 60`）；memcg 可独立设置
  （sc_swappiness → mem_cgroup_swappiness，:244-248）——独立值仅 cgroup
  **v1** 的 memory.swappiness 旋钮（memcontrol-v1.c:1988 为其 write 侧），
  cgroup v2 已移除该旋钮
- **cgroup v2 终局语义**（2026-11-05 网络取证，torvalds master，"cgroup v2
  swappiness 语义细节"⚓收口）：
  - **无文件**：v2 memory 控制器接口表 memory_files[]（mm/memcontrol.c）里
    没有 swappiness 项——v2 没有 memory.swappiness 旋钮
  - **机制侧实证**：`mem_cgroup_swappiness()`（mm/swap.h）只在
    `!cgroup_subsys_on_dfl()`（=v1 挂载）且非 root memcg 时读 per-memcg 值；
    **v2 下恒返回全局 vm_swappiness**（per-memcg 字段本身也圈在
    CONFIG_MEMCG_V1 编译开关内，include/linux/memcontrol.h）——v2 里 memcg
    回收的比例权重没有第二套
  - **唯一替代物**＝`memory.reclaim` 的嵌套键 `swappiness=`（range
    [0-200] 或 max=只收匿名页）——只对**本次写触发的那轮回收**生效，
    非持久 per-cgroup 旋钮；**6.11 才引入**（6.10 及以前连这个键都没有，
    Documentation/admin-guide/cgroup-v2.rst 逐版本比对）。老 v2 内核上
    memcg 级只剩全局 vm.swappiness 管比例 + memory.swap.max/swap.high 管量
- DB 惯例 vm.swappiness=1~10（**实践惯例，非源码结论**）：目标是让 file 页
  （页缓存可快速重生）优先让路，少碰匿名页；**=0 不是"禁用 swap"**，极端
  匿名压力下仍会换出甚至先 OOM
- **版本注记**：3.x/4.x 的 get_scan_count 有"无 file 页可收时强制扫 anon"的
  特例分支，swappiness=0 时仍可能换出；7.1 是纯比例模型。跨版本别把一个
  结论当普适

## OOM 全链路（mm/oom_kill.c）

触发 → `dump_tasks`（:413-422，`sysctl_oom_dump_tasks=1` :58 默认开，dmesg
里的全进程内存表就是它打的）→ `select_bad_process`（:362）按 **oom_badness**
（:191-199）打分选受害者 → kill + **oom_reaper**（:508-511）异步收割地址空间
加速释放。

- **打分口径**：badness ≈ 进程驻留页数 + 基础分，再被 oom_score_adj 线性平移：
  - 现代接口 `/proc/<pid>/oom_score_adj` 取值 **-1000..1000**
    （include/uapi/linux/oom.h:9-10）；**-1000 = 免死**（oom.h:6 注释明言）
  - 旧接口 oom_adj（-16..15，uapi/oom.h:18-19）**已弃用**——
    《实战》笔记里"-17~15"是旧口径混写，以源码为准
- **DB 联动（高价值）**：vastbase 主进程被 OOM kill 的现场特征 =
  dmesg "Out of memory: Killed process … vastbase" + log_analysis 侧实例
  突然重启记录（`log-analysis.md`）；**分层判**：OS 层 OOM 说明
  max_process_memory+共享内存+页缓存总账超了物理内存（`parameters.md` 组 5
  的配比核算），而 53200 是 DB 自己的限额拦截——**两者是两层闸门**
  （DB 限额 → 53200，见 `operator-memory.md`；OS 物理耗尽 → OOM kill）
- oom_reaper 只收割地址空间不等退出：**老内核（3.10）没有 oom_reaper**，
  kill 后释放慢、二次 OOM 概率高——env-A 档注意

分诊入口：OOM 四型（内核 killer/cgroup/库侧 53200/换页前驱）见
`../troubleshooting/oom-analysis.md`。

## 页缓存与数据库：双缓存结构

- VastBase 的 shared_buffers 是**用户态**缓存（见 `buffer-manager.md`），OS 页缓存
  是**内核态**第二层——数据文件读路径两次缓存命中判定不同层；AWR 命中率
  低但物理读也低时，考虑 OS 页缓存在兜底
- 文件页脏写回不是即时：write 进 page cache 即返回，真正落盘由回写线程异步
  完成（全链路见 `io-storage.md`）——**fsync 才是库的持久化闸门**
  （`commit-sync-events.md`）
- 缓存抖动判据：workingset refault（mm/workingset.c:546 workingset_refault；
  驱逐后很快又被读回=工作集大于缓存），/proc/vmstat 的 workingset_refault
  计数持续涨 = 页缓存容量与工作集不匹配，加内存或收数据量，调参救不了

## tmpfs 多实例：配额独立，物理内存同一池

- **每个 `mount -t tmpfs` = 独立实例**：各自 superblock/shmem_sb_info
  （mm/shmem.c:164 SHMEM_SB），size/nr_inodes 配额与页池互不共享；默认
  size=**物理内存一半**（shmem.c:147-149 `totalram_pages()/2`；fill_super 注释
  原话 "per tmpfs instance"）——多个实例默认上限相加超 RAM 数倍属正常：
  **上限不是预留**，挂载不占内存，写多少占多少
- **配额互不影响，物理内存互相竞争**：/run 填满不占 /dev/shm 的配额；但所有
  实例的页都是真实 RAM（meminfo `Shmem` 总账），多实例合计挤占匿名页/页缓存
  → 回收换出（shmem 页可 swap，shmem_swapin_folio 族）或 OOM；内核**不做
  跨实例总量协调**
- **SysV 与 POSIX 共享内存走不同实例**（判上限别混）：
  - SysV（shmget）：内核内部实例（shmem.c:46 `shm_mnt`、:5436 kern_mount，
    fill_super 对 SB_KERNMOUNT 不设 blocks 上限、SB_NOUSER）——总量上限=
    `kernel.shmall`（ipc/shm.c:721-722 newseg：shm_tot+numpages>shm_ctlall →
    ENOMEM），**不受任何 tmpfs 挂载 size 影响**
  - POSIX（shm_open）：在 /dev/shm 挂载下建文件 → 吃**该挂载**的 size；
    Oracle AMM 要求 /dev/shm ≥ MEMORY_MAX_TARGET、不足 ORA-00845 的根源即此
- 判读：单实例用量 `df -h -t tmpfs`（statfs 读各实例 sbinfo 计数）；全局真实
  占用 `grep Shmem /proc/meminfo`（全部实例+SysV/POSIX 段总账，且 Shmem 已
  计入 Cached——见 free 口径节，"Cached 高=可回收"会被高估）

## shmem 与 swap：共享内存可换出，三道闸 + 一个从不换的例外（2026-11-23 立）

- **默认可换出**：tmpfs/SysV/POSIX 共享内存页都是 swap-backed 页，回收不能
  像文件页那样"丢弃重读"，只能换出到 swap——`shmem_writeout`
  （mm/shmem.c:1594；旧内核函数名 shmem_writepage）；再访问走 major
  fault 从 swap 换回（`shmem_swapin_folio`，:2290）。**换出≠丢数据**，
  代价是再访问延迟 + swap IO
- **三道闸让它不换**（shmem_writeout 入口两个 if，:1604-1607）：
  1. `SHMEM_F_LOCKED`（:1604；shmctl SHM_LOCK 置位/解除 :2939-2947）——
     锁定段的已驻留页钉死；受 RLIMIT_MEMLOCK 管（Oracle lock_sga 同层）
  2. `sbinfo->noswap`（字段 :123、闸 :1604、fsparam "noswap" :4531、
     解析 :4685-4690）——**tmpfs noswap 挂载项**，现代内核按实例整段豁免
     （:4842 注释：无反向 "swap" 项，noswap 不可事后撤销）
  3. `!total_swap_pages`（:1607）——**无 swap 设备**（swapoff 机）：
     shmem 无处可换 → redirty 页回 LRU = **不可回收的钉死 RAM**，只顶
     水位直到 OOM。DB 机不开 swap 时 /dev/shm 大文件 = 零回收保护
- **swap 满同样换不出**：`folio_alloc_swap` 失败（:1682 起）→ recalc 后
  页放回——换出失败不丢数据，全部转化为内存压力
- **从不换的例外 = hugetlb 显式大页**：预留制、不进 LRU、无 swap 语义
  （见显式大页节）——DB 防 shared_buffers 被换出的正道就是开大页
- **PG/VastBase 主共享段默认可换出**：Linux 主段走 SysV shmget
  （sysv_shmem.cpp；SHM_HUGETLB 见大页节）→ 落 shm_mnt 内部实例
  （shmem.c:46）→ 命"默认可换出"语义。**不开大页时 shared_buffers
  整段都可能被换到 swap**——buffer 池自己的冷热替换是进程内另一层，
  与 OS 层整段可换不冲突、别混
- 判读：si/so（vmstat 换出速率）+ pgmajfault（shmem 换回证据）+ meminfo
  `Shmem` 与 `Swap` 对账；swapoff 机直接看 Shmem 占比与 OOM 距离

## tmpfs 写失败 errno 判定：报文区分 ENOSPC/ENOMEM + OOM 杀不到 tmpfs（2026-12-02 立）

**场景**：VB 的 pg_stat_tmp（或 /dev/shm 类目录）放 tmpfs 上，
"系统内存不足但 tmpfs 没满（df 未满）"时写统计文件，内核给什么 errno？

- **两代内核同构（3.10.108 与 7.1-rc4 实取对账）**——errno 三条路
  （3.10 shmem_getpage_gfp :1191-1206；7.1 shmem_get_folio_gfp 族）：
  1. **tmpfs size 配额满**（`sbinfo->max_blocks` 对比 ≥，即 df 满了）→ ENOSPC
  2. **vm 记账失败 → ENOSPC**：★普通 open() 创建的 tmpfs 文件
     **本来就带 NORESERVE**（3.10 shmem_mknod 传 VM_NORESERVE →
     info->flags :1451，写路径每页过 shmem_acct_block :1191；
     7.1 同构传 VMA_NORESERVE_BIT → SHMEM_F_NORESERVE）——
     每写一页都调 security_vm_enough_memory，**overcommit_memory=2
     且 Committed_AS≥CommitLimit 时打回 ENOSPC**。注释原话
     "reports shmem_acct_block failure as -ENOSPC not -ENOMEM"
     （3.10 :155）。另有 inode 配额耗尽 ENOSPC（shmem_reserve_inode）
  3. **页分配失败（真内存耗尽，已过记账）恒 -ENOMEM**：
     `shmem_alloc_page` 返 NULL → -ENOMEM（3.10 :1204-1206）
- **★判定锚："No space left on device" + df 未满 = vm 记账拒绝
  （overcommit_memory=2 的 commit 账户不足），不是 tmpfs 满**——
  系统级 commit 是 tmpfs 的隐藏配额，mount size 只是小配额
- **pglog 报文随 errno 走**：openGauss/VB 统计写失败报
  `could not write temporary statistics file "pg_stat_tmp/...": %m`
  （pgstat.cpp:6037，errcode_for_file_access + %m=strerror），
  **LOG 级不宕库**——后果是该周期统计文件写失败/统计丢失，
  autoanalyze/监控口径受损；同理 `could not open temporary statistics
  file`（:5947）
- **OOM 分叉判定（两路只各有一半）**：
  - **记账拒绝路（ENOSPC）不触发 OOM**：security_vm_enough_memory 是
    纯检查，页分配之前就打回，不进 direct reclaim/OOM killer 链——
    "会不会 OOM"答案=不会，但写也失败
  - **页分配失败路（ENOMEM）才带 OOM**：order-0 带 reclaim 分配在
    回收无效时触发 OOM killer；killer 按 RSS 挑无辜进程杀
    （write() 路径 shmem 页是纯 page cache 不在 RSS，杀不到 tmpfs），
    tmpfs 若是内存大户则反复 OOM 循环直至 panic/人工介入
- **★实判例（2026-11-29 客户 HIS 现场，2026-12-02 多轮修正）**：
  pg_stat_tmp 放 tmpfs，每周 gs_probackup 全备 01:00:01 启动后
  **21~47 秒内秒级突发 146 条** `could not write ... No space left on
  device`（0 条 open 失败=纯 write 阶段），窗口自愈。当日 OSW meminfo：
  **overcommit_memory=0**（sysctl.conf 实拍）、guess 公式余量 642G、
  Committed_AS 357G/上限 510G、MemFree 84~103G——**内存记账两路全部
  排除，初版"mode2 commit 顶穿"结论被现场 sysctl 否决（已改正）**；
  铁证指向 size 配额：机器级 **Shmem 在报错窗口精确鼓包 +0.92G 后缩回
  （=1G tmpfs 从 76M 灌到顶的形状）**、du 峰值 151M=stat(75M)+tmp(75M)
  常态组合、df 口头值 2G 与 1G 冲突（从未落纸）。**待闭合一环：现场
  `df -h /stat_tmp /stat_tmp/pg_stat_tmp /tmp` + `mount | grep`——
  真实 size 与是否有嵌套挂载/共池（/tmp 同实例假设）**。机制教训：
  tmpfs write 阶段 ENOSPC 内核仅 size 配额与 vm 记账两路，前者查
  挂载真值不查口头值，后者查 sysctl 模式+当日 OSW
- **判定树**：pglog 报 ENOSPC → 先 `df -h` 该 tmpfs：满=清文件/挪目录；
  **未满=查 `sysctl vm.overcommit_memory`（预期 2）+ `/proc/meminfo`
  CommitLimit vs Committed_AS**（记账顶穿，处置见下）；
  报 Cannot allocate memory → 查 free 的 available + swap 有无——有 swap
  则 tmpfs 页可换出（变慢不报错），swapoff 机则 tmpfs 页=钉死 RAM
  （见上节"无 swap 三道闸"）
- **处置矩阵（记账顶穿型）**：①加 swap / 提高 vm.overcommit_ratio
  → CommitLimit 上移；②pg_stat_tmp 挪回普通 fs——普通文件脏页是
  可回收 page cache，**不走 per-page vm 记账，无此 ENOSPC**（代价：
  stats 写走盘 IO，但频率低）；③压 pgstat.stat 体积（语句级统计瘦身）
  ④**勿盲改 overcommit_memory=0**——DB 机设 2 通常为防 OOM 的主动
  选择，改掉换一种风险暴露
- **★复现实验（2026-12-02 env-A 实测闭环）**：双 tmpfs（一块给
  stats_temp_directory、一块灌数据吃 commit）+ `overcommit_memory=2`：
  - **guess 模式（=0）的记账闸是实际空闲页不是 Committed_AS**——实测
    Committed_AS 顶穿 8G 后 4MB dd 照写成功；想复现记账拒绝必须切 mode 2
  - mode2 + Committed_AS 贴 CommitLimit：**296 条 pglog 原句
    `could not write temporary statistics file ".../pgstat.tmp": No
    space left on device`**（窗口 10:27:27~10:31:37 秒级突发后自愈）、
    df 显示 tmpfs 仅用 1%、**当天 dmesg OOM=0**——客户现场三特征全部
    复刻，机制定论闭环
  - 挤压的副作用比目标现象广：**fork 失败**（`fork: Cannot allocate
    memory`）、**动态库加载失败**（`cannot map zero-fill pages`）——
    若客户现场真是 mode2 顶穿，不止 pgstat 在静默失败，任何新进程/
    新映射都在失败，排查时别只盯 pglog
  - 实验工程教训：挤压态下 shell 的 fork 不可用 ⇒ 恢复动作必须在
    挤压**开始前**预置成免 fork 的常驻进程（python 直写
    /proc/sys/vm/*），靠脚本尾部顺序执行的 release 会被 fork 失败
    打断（本次真实踩中：挤压卡在共享测试机 2 分钟，SSH 认证都被
    顶掉）；另外目录 chmod 666 会去掉执行位，进程进不去——别对
    目录用 666



## 透明大页（THP）

- 开关族 `transparent_hugepage_flags`（mm/huge_memory.c:59）：always/madvise/
  never + defrag 策略位；**khugepaged** 后台线程负责合并
- DB 场景的实践惯例（非源码结论）：THP=always 会带来分配时同步碎片整理
  （defrag）导致的延迟尖峰与内存放大（2MB 粒度占用），数据库机器常配
  **never 或 madvise**；判读现场：`cat /sys/kernel/mm/transparent_hugepage/enabled`
- **compact_stall 判读（AWR THP 表新增）**：/proc/vmstat `compact_stall`=直接
  压缩停顿次数（khugepaged/alloc 触发的同步压缩），**>0 且增长 = 碎片化严重、
  分配卡顿的元凶**——DB 延迟尖刺与它同窗，几乎可定位到 THP=always + 内存
  碎片；`compact_fail`=压缩失败、`thp_fault_alloc`=fault 路径大页分配、
  `thp_collapse_alloc`=khugepaged 合并
- **碎片状态（/proc/buddyinfo，AWR Memory fragmentation 节）**：buddy 分配器
  每 zone 每 order 的空闲页计数。判读：**碎片率 = 1 − (order≥9 空闲页 / 总
  空闲页)**，即"空闲内存里拿不出 2MB 连续块的比例"——**碎片率>50% 且总空闲
  足够 = 碎片化**（order0 单页满天飞、连 2MB 都拼不出），THP/大页分配失败
  的前兆；此时 compact_stall 会同步涨（碎片触发直接压缩）。碎片率低但
  compact_stall 高 = 分配突发而非持续碎片

## 显式大页（hugetlb）：预留制，与 THP 是两套账

- **两套大页并存，/proc/meminfo 分开记**：THP（透明，上节）走
  `AnonHugePages/ShmemHugePages/FileHugePages`（meminfo.c:142-148）；显式大页走
  `HugePages_Total/Free/Rsvd/Surp + Hugepagesize + Hugetlb:`（meminfo.c:173 →
  hugetlb.c:4533-4552 hugetlb_report_meminfo）——判读先分清看的是哪套
- **预留制 + 碎片条件**：`vm.nr_hugepages` 走 set_max_huge_pages
  （hugetlb.c:3746，store 入口 :4063）**逐页圈物理连续内存**——运行时写入在
  内存碎片化后分配不满（回显 < 写入值），**关键库机器用 grub hugepages= 启动预留**
  最可靠；`nr_overcommit_hugepages`→Huge_Surp（超发页，可回收）；进程预留未触碰
  =HugePages_Rsvd
- **DB 侧**（判读别混）：
  - **VastBase/openGauss 支持显式大页**：GUC `enable_huge_pages`（attr_storage）
    + `huge_page_size`（**单位=BLCKSZ 块数**；0=取系统默认，读不到兜底 2MB）；
    GetHugepageSize 组 `SHM_HUGETLB`+尺寸位移编码进 shmget
    （sysv_shmem.cpp:82-118，6.0.0 树实锚；GUC 默认值定义位在 6.0 分表 guc
    未定位——部署核对以 `show enable_huge_pages` 为准）
  - Oracle：use_large_pages + SysV SGA 路线；lock_sga 受 RLIMIT_MEMLOCK 管
    （memlock rlimit），与 Linux 显式大页预留是两层配合
- 判读：`grep -i huge /proc/meminfo`——**Free 长期 0 且 Surp>0 = 预留不足在吃
  超发**（该加预留或加 huge_page_size 对齐）；Total<写入值 = 碎片没分满

## 页表（PageTables / VmPTE）：fork 税与大页收益的读数

- 口径：`/proc/meminfo` 的 `PageTables`（全机已分配页表页）、
  `/proc/<pid>/status` 的 `VmPTE`（单进程）；渲染同 fs/proc/meminfo.c
  锚（见来源）
- 数学：每 2MB 已映射地址空间占 1 张 4KB PTE 页 → **页表量 ≈ 活跃映射量/512**。
  例：300G 全触达共享内存 ≈614MB 页表

**fork 的三层账（拷地图不拷领土；kernel 函数级锚，基线同 cgroup 节取法）**：
- **第 0 层·为什么拷页表**：fork 契约=子进程地址空间视图与父逐位相同，页表即视图；
  不能懒建（无法预知首访地址）、不能共用一张表（之后 COW/改权限要各自演化 PTE）——
  **fork 拷映射记录，一页数据不拷**（dup_mmap→copy_page_range）
- **第 1 层·逐映射判定**：PRIVATE 已触达=拷 PTE+页引用+1+**父子写位双清零**（布防）；
  **SHARED（共享内存）=拷 PTE+引用+1+保留可写**（本来共享，无 COW）；swap 项照抄；
  空洞无 PTE 可抄
- **第 2 层·数据页何时真拷（COW 惰性）**：PRIVATE 页**纯读永不拷**；**首次写**→
  do_wp_page：引用>1 → wp_page_copy（此刻才分配新页+拷内容，env-E 的
  72,646 次/283MB 全在此）；引用=1 → wp_page_reuse（免拷复用——**每页只拷一次**，
  风暴自熄的机制）；SHARED 页**连写都不拷**
- 归位口诀：**fork 税=地图大小（页表），COW 风暴=写行为+私有页数，共享内存两头都免数据拷**
- **判读"过大"**：VmPTE/PageTables 明显超过"映射量/512"的应有量，或单进程
  VmPTE 达 GB 级且 HugePages 未启用 → 页表肥大。危害不在驻留（几百 MB 无妨），
  在 **fork 税**：`dup_mmap`（mm/mmap.c:1731）逐 VMA 调 `copy_page_range`
  （调用点 mm/mmap.c:1840）按页表总量整拷——GB 级页表
  = 秒级单核停摆，且遍历中把父进程 MAP_PRIVATE 页改只读，引发 COW 风暴 +
  全核 TLB 广播（env-E 实测：fork 停摆 3.2s + 4.5s 风暴；VmPTE ≈5GB 已现场实查确认
  2026-11-05，成分拆解仍开⚓——共享区理论份额仅 ~0.6G，见
  `../cases/case-env-E-sys-spike-archiver-fork-202611.md` 与
  `../troubleshooting/cpu-sys-high.md` fork 税节）
- 处置（按优先序）：①归档改 archive_dest=不经 fork（零成本，pgarch.cpp:608）；
  ②posix_spawn 化（零页表拷贝，见 cpu-sys-high）；③`enable_huge_pages`——
  共享区份额归零但占总量比例待拆解；**私有集 COW 风暴谁也治不了**（架构问题）；
  THP 不解决此问题（私有匿名页动态合并，另有拆分坑）
- 采集现状：PageTables 已在 AWR OS Memory Usage 表；VmPTE（进程级）未采集
  ——诊断 fork 税时手工 `grep VmPTE /proc/<主进程pid>/status`
- 关联：VmPTE 越大，`smaps_rollup` 的页表走查越慢、持 mmap_lock 越久——
  见下一节 PSS 读取

## PSS 读取（smaps_rollup）：内核路径、卡点与触发条件（2026-12-03 立）

进程 PSS（Proportional Set Size）没有计数器，只能由内核**实时走查目标进程页表**
算出。`/proc/<pid>/smaps_rollup` 一次输出全进程汇总，`/proc/<pid>/smaps` 按 VMA
分段输出；两者的 PSS 算法是同一份代码。页表很大（VmPTE 达 GB 级）时，读取代价
与锁定范围都随页表规模放大，是监控自身拖慢实例、放大 fork 停顿的一条独立路径。

**总表：**

| 维度 | 结论 |
|---|---|
| 计算对象 | mm 的页表；PSS 不是 per-thread |
| 主成本 | (VmPTE/4KB) × 512 个 PTE 槽 + 每张 PTE 页一次锁；槽扫描与 RSS 无关，present 页另加 `smaps_account` |
| 主卡点 | mmap_lock 读锁（rwsem）；PTE 页锁；swap/shmem 附加锁 |
| 让路 | 只在 VMA 之间；单个巨大 VMA 内不让路 |
| 触发条件 | 页表大；未用大页/THP（无 pmd 捷径）；单大 VMA；present 页多；并发缺页/建退线程；多读者 |
| 线程数 | 单次读取不 ×N；线程栈约 +1 张 PTE 页/线程；并发竞争次线性上升；按 tid 逐个读才 ×N |
| 线程模式 | 所有 worker 同一 mm；读任一 tid 影响全实例；PID/TGID = leader TID；连接通常不经 `dup_mmap` |
| 归因 | PSS 不能按线程分摊；共享段进程级计一次；跨进程由 mapcount 摊分 |

### 口径

- PSS = 每个驻留页按 mapcount 摊分：`pss = PAGE_SIZE / mapcount`；内部用 12 位
  定点（`PSS_SHIFT 12`，fs/proc/task_mmu.c:841-858），输出时右移 12。页被 N 个
  映射引用则每个映射计 1/N；同一进程内映射两次也各计一半。
- **PSS 是采样快照，不是精确账本**：mapcount 在不持 folio 锁的情况下读取，源码
  注释明确"snapshot can be slightly wrong"，migration 项尤其不可靠
  （task_mmu.c:945-988，尤其 971-975）。小幅抖动正常，判泄漏看多时点趋势。
- `smaps_rollup` 额外输出 Pss_Anon/Pss_File/Pss_Shmem（task_mmu.c:1336-1347）；
  `smaps` 没有这三项，需要按 VMA 自行求和。
- swap PTE 不进入 Pss，单独记 Swap/SwapPss（task_mmu.c:1038-1050）。

### 关键调用链（v7.1-rc4 源码）

| 阶段 | 函数 | 位置 | 关键行为 |
|---|---|---|---|
| 打开 | smaps_rollup_open | task_mmu.c:1532-1559 | proc_mem_open(PTRACE_MODE_READ) 取 mm 并持引用；无权限即失败 |
| 加锁 | show_smaps_rollup → mmap_read_lock_killable | task_mmu.c:1397-1418 | 主体过程持 mmap_lock 读锁（写者等待时在 VMA 间放锁重取）；可被致命信号打断的只是"等锁" |
| VMA 循环 | vma_next / for_each_vma → smap_gather_stats | task_mmu.c:1421-1498,1289-1324 | 逐 VMA 走查；遇写者等待才放锁重取（见风险 2） |
| 页表走查 | walk_page_vma → __walk_page_range | pagewalk.c:746-764,407-434 | ops.walk_lock=PGWALK_RDLOCK，断言 mmap_lock 已持有（:437-444） |
| PMD 层 | walk_pmd_range | pagewalk.c:96-183 | 逐 PMD；smaps 未注册 pte_entry，不触发 split_huge_pmd，直接交给 pmd_entry |
| PTE 层 | smaps_pte_range → pte_offset_map_lock | task_mmu.c:1108-1133（锁 :1122） | smaps 以 pmd_entry 为入口自行扫 PTE 页：**每张 PTE 页加锁一次**，扫完 512 项再解锁；映射失败置 ACTION_AGAIN |
| PTE 记账 | smaps_pte_entry | task_mmu.c:1018-1062 | 逐 PTE 取 page：present 走 vm_normal_page，swap 走 swp_swapcount |
| 摊分 | smaps_account | task_mmu.c:916-989 | refcount==1 快路径直接全计；否则逐子页读 mapcount 后除以 mapcount |
| THP/hugetlb | pmd_trans_huge_lock / huge_pte_lock | task_mmu.c:1115-1120,1240-1263 | pmd 级处理，避免逐 4K PTE；仍按复合页子页摊分 |

`/proc/<pid>/smaps` 走 seq_file：m_start 对 smaps 强制取 mmap_lock 读锁
（per-VMA 锁只用于 maps；smaps/numa_maps 因走页表必须持 mmap_lock，
task_mmu.c:151-170），m_stop 释放后才把缓冲拷回用户（task_mmu.c:275-341）。
因此它的锁范围是"本次 read 覆盖的 VMA 段"。

### 风险清单（页表大小是主因，不是唯一）

页表大小决定主成本与持锁时长，但风险还有独立来源：锁语义、并发事件、VMA
数量、语义近似、采集方式。以下 5~11 与页表字节数没有直接关系。

1. **走查量按页表项数计，不按驻留页数计**
   `smaps_pte_range` 对已分配 PTE 页内的 512 个槽逐项调用 `smaps_pte_entry`，
   pte_none 也要过一遍（task_mmu.c:1127-1128）。稀疏映射只要 PTE 页已分配就
   全额付费：1GB 页表 = 26.2 万张 PTE 页 = 1.34 亿个页表项 + 26.2 万次 PTE
   页加解锁。量级抽样（开发机（kernel 6.6），仅作数量级参照）：16GB 虚拟区间 /
   VmPTE 32.9MB ≈ 8ms；64GB / VmPTE 131MB ≈ 30ms，约 0.23ms 每 MB 页表。
   该抽样是稀疏映射（每 2MB 仅 1 页驻留），`smaps_account` 调用少，属于
   **下限**；全驻留 4K 页时每个 present 页都要摊分，耗时高于此估算，按秒级
   预留。env-E 的 VmPTE≈5GB 对应单次读取至少 1s 量级。
2. **mmap_lock 读锁阻塞写者**
   写者包括 fork 的 dup_mmap（进程模式）、mmap/munmap/mprotect/mremap、
   `pthread_create` 的栈 mmap/mprotect、exec、exit_mmap。
   `smaps_rollup` 只在 VMA 之间检查 `mmap_lock_is_contended` 并放锁重取
   （task_mmu.c:1431-1497）；**单个巨大 VMA（共享内存段是典型）内部不让路**，
   整个走查期间写者排队。进程模式下与 fork 税叠加时，归档/建连等 fork 路径
   的停顿被放大
   （`../cases/case-env-E-sys-spike-archiver-fork-202611.md`、
   `../troubleshooting/cpu-sys-high.md` fork 税节）。
3. **PTE 页锁与目标进程缺页竞争**
   走查对每张 PTE 页持 pte 锁扫 512 项；目标进程在同一 PTE 页上的缺页需要排队。
   多个读者（vtop/smem/psutil/自建监控）并行时，CPU 成本按读者数叠加。
4. **信号不能中止走查**
   走查内只有 `cond_resched`（task_mmu.c:1131），没有 fatal_signal 检查；
   SIGKILL 要等系统调用返回用户态才处理。外层 `timeout` 只能让读进程的用户态
   退出，内核里的走查仍会跑完——超时设置不能当作 CPU 保护。
5. **swap 页面额外取锁**
   每个 swap PTE 调 `swp_swapcount`（task_mmu.c:1042），7.1 实现中要取 swap
   cluster 锁（mm/swapfile.c:1929-1949）。大量换出的进程 PSS 读取更慢。
6. **shmem 映射的两处额外扫描**
   每次进入 smap_gather_stats 先调 `shmem_swap_usage`（task_mmu.c:1309）：
   shmem 对象有换出页、且 VMA 只映射对象一部分时，它按 VMA 区间扫一遍
   xarray（mm/shmem.c:1030-1053）；无换出页或 VMA 映射整个对象时走聚合快路径。
   私有可写映射还会切到 smaps_shmem_walk_ops（task_mmu.c:1298-1317）：PTE 页
   已分配时，每个 pte_none 的 4KB 洞调一次 `smaps_pte_hole` →
   `shmem_partial_swap_usage`，做一次 xarray/RCU 查询（mm/shmem.c:997-1021）；
   整个 PMD 无 PTE 页时按 2MB 洞聚合调用。共享或只读 shmem 映射不受逐洞影响。
7. **权限与版本**
   读取需同 uid 或 CAP_SYS_PTRACE（PTRACE_MODE_READ；目标不可 dump 时同 uid
   仍需 CAP_SYS_PTRACE）。3.10 内核
   （env-A CentOS 7）没有 smaps_rollup（v3.10.108 源码核实，见来源），只能读
   smaps，代价同量级且锁范围按 read 分段。
8. **VMA 数量本身也是固定开销**
   rollup 逐 VMA 调 `smap_gather_stats`；每个 shmem VMA 还先做一次
   `shmem_swap_usage` 判定（task_mmu.c:1427-1498,1309）。线程栈、malloc
   arena、大量小映射会抬高 VMA 数，页表不大也有逐 VMA 成本。
9. **THP 拆分 / NUMA 迁移引发重试**
   上层页表项不稳定（PUD/PMD）时 `walk_pmd_range` 置 `ACTION_AGAIN` 重走
   （pagewalk.c:121-124,152-153,177-178）；`smaps_pte_range` 的
   `pte_offset_map_lock` 失败也会重走
   （task_mmu.c:1122-1126）。khugepaged、THP split、NUMA balancing 活跃时，
   读取耗时上升与页表字节数无直接关系。
10. **exec 与退出期间读取会等待**
   打开时 `mm_access` 取 `exec_update_lock` 读锁（kernel/fork.c:1401），
   `exec_mmap` 持写锁期间打开 smaps_rollup 会阻塞到 exec 结束
   （fs/exec.c:848,1284）；读取期间 `show_smaps_rollup` 持 mm_users
   （task_mmu.c:1411,1511），进程退出要等本次读取完成。两者与页表大小无关，
   等待时长受其影响。
11. **汇总不是原子快照**
   rollup 逐 VMA 累计，遇写者等待会放锁重取（task_mmu.c:1431-1497）；不同
   VMA 的数字来自不同时刻，再叠加 mapcount 快照，PSS 只能当近似值。

### 线程数的影响（tid 即线程；PSS 是 per-mm）

先分清四个问题：

| 问题 | 结论 |
|---|---|
| 单次走查量是否 × 线程数 | 否，走查对象是 mm，不是线程 |
| 线程栈是否计入并被扫 | 是，约每线程 1 张 PTE 页（4KB），量级很小 |
| 并发锁竞争是否随线程数上升 | 是，次线性；抬高延迟与抖动，但不乘 N |
| 按 tid 逐个读是否 ×N | 是，N 次同一 mm 全走查，这是采集方式导致 |
| 影响范围 | 共享 mm 下覆盖全部线程；进程模式只覆盖该 mm |

- **单次读取不按线程数成比例放大**：`smaps_rollup_open` 经 `proc_mem_open` →
  `mm_access` → `get_task_mm(task)` 取的是 `task->mm`（fs/proc/base.c:837-857、
  kernel/fork.c:1369-1382）；线程由 `CLONE_VM` 创建，直接共享 `oldmm`
  （kernel/fork.c:1582-1593，`mmget(oldmm)`，不走 `dup_mm`）。页表走查的对象是
  这个 mm，不是线程。因此同一进程内任一线程（tid 即线程，`/proc/<tid>` 每个
  线程一个目录项）的 `/proc/<tid>/smaps_rollup`
  结果相同（PSS 没有"每线程份额"），读一次就覆盖全进程地址空间。
- **会被放大的是"按 tid 逐个读"的采集方式**：N 个线程就是 N 次对同一 mm 的
  完整走查（内核不去重），成本 ×N，且 N 个读者同时持 mmap_lock 读锁、争 PTE
  页锁。按 tid 读不会得到额外信息，因为每个 tid 读到的是同一份 mm 数据。
- **线程确实会增加被扫的页表，但量级有限**：每条用户栈是一个 VMA，只有已触达
  栈页才分配 PTE 页；按每线程 1 张 PTE 页估，1000 线程约 +4MB 页表
  （约 +1ms 走查）。决定主成本的是共享内存/大映射的页表，不是线程数。
- **高并发线程抬高单次读取的延迟与抖动**：线程建退（栈的 mmap/munmap）是
  mmap_lock 写者，与读取互斥；大量线程缺页会与走查争同一张 PTE 页锁。表现为
  延迟上升与波动，不是与线程数成正比。
- **进程模式与共享 mm 模式的差别在"要读几个 mm"**：进程模式每个后端一个 mm，
  逐个采集后端就是逐 mm 走查；所有 worker 共享一个 mm 的模式下，一次读取覆盖
  全部 worker，但单次走查覆盖的地址空间更大。
- **PID/TID 关系**：进程号（PID/TGID）= 线程组 leader 的 TID；postmaster 是
  leader，所以它的进程号就是 postmaster 线程号。worker 的 TID 不同、TGID 相同，
  都在 `/proc/<pid>/task/<tid>` 下。线程模式下读任何一个 tid 的
  `smaps_rollup` 都是同一个 mm、同一把 mmap_lock，**不存在"换一个线程规避"**。

### 线程级归因与去重（PSS 不能按线程分摊）

- PSS/RSS 的统计单位是 mm，内核不记录"这一页属于哪个线程"；同一进程内所有
  线程（tid）的 `/proc/<tid>/smaps_rollup` 读到的都是同一份全进程数据。把 N 个
  tid 的 PSS 相加，结果约等于 N × 进程 PSS，共享部分被重复计算 N 次。
- 正确的去重口径：
  1. 进程级读一次 `smaps_rollup`，共享内存、共享库、共享映射各计一次。
  2. 跨进程共享页由 PSS 的 mapcount 摊分（task_mmu.c:976-988）；多个进程的
     PSS 可以相加，同一进程多个线程的 PSS 不能相加。
  3. 需要线程私有量时只取线程私有 VMA（用户栈）。内核没有 tid→栈 VMA 的
     直接映射：`/proc/<tid>/stat` 的 startstack 是 `mm->start_stack`
     （主线程栈，fs/proc/array.c:612），esp 除 core dump 外被清零
     （array.c:493-506）；可用 `/proc/<tid>/syscall` 的 sp（仅线程处于系统
     调用时可得，fs/proc/base.c:675-697）落在哪个 VMA 来近似定位，可靠做法是
     进程内 `pthread_getattr_np`。
  4. 堆页与共享内存没有可靠的线程归属：glibc arena/tcache 只是缓存归属，页面
     可被其他线程复用；allocator 统计只能作参考。

### 现场判据：PSS 读取与大页表实例的本地连接变慢同时出现

现象：1.x GB 页表的环境读 VastBase 进程的 `smaps_rollup` 时，本地 psql
连接慢/卡；perf 同时看到 `smaps_account` 热点与 `rwsem`/`mmap_lock` 等待。

判定链（均有源码锚）：

1. 读取方在 `show_smaps_rollup` 持 mmap_lock 读锁走页表（task_mmu.c:1416）；
   1GB 页表约 1.34 亿个 PTE，`smaps_account` 是预期热点（task_mmu.c:916-989）。
   本环境未启用 THP/hugetlb 时全部是 4K PTE，没有 pmd 级捷径：
   1.x GB 页表 ≈ 30 万张 PTE 页、1.3~1.8 亿个 PTE 槽，`smaps_account`
   对每个 present 4K 页调用一次，走查成本处于该模型的最高档。
2. 连接路径的写者分两种模式：
   - 进程模式：postmaster fork，`dup_mmap` 取 `mmap_write_lock_killable(oldmm)`
     （mm/mmap.c:1739），与读锁互斥；写者在 `rwsem_down_write_slowpath` 等待。
   - 线程模式：连接通常由既有 worker 线程处理，不经 `dup_mmap`；若线程池
     扩容新建 worker，写者是 `pthread_create` 的栈 `mmap/mprotect`。会话
     初始化还会走 `brk/mmap`。这些都要 `mmap_lock` 写锁；具体写者以 perf
     调用链为准，不会出现 `dup_mmap`。
3. 写者排队后，读侧在 VMA 间放锁重取也可能被写者挡住
   （task_mmu.c:1435-1438），两侧都表现为 rwsem/mmap_lock 等待。
4. 共享内存是单个巨大 VMA 时，读锁在整段走查期间不释放，写者要等满整个
   走查时间；进程模式下随后还要付 `copy_page_range` 的 fork 税（mm/mmap.c:1840）。
5. 进程模式下连接延迟 = 等读锁 + 拷贝页表两段；线程模式没有 `copy_page_range`
   段，只有等读锁与其它 mmap 操作。

卡点归属与误判边界：

| 检查 | 判定 |
|---|---|
| 读侧 perf 见 `smaps_account` | 读侧在走页表，热点符合预期 |
| 进程模式 postmaster 栈见 `dup_mmap` → rwsem 写等待 | 连接 fork 在等读锁 |
| 线程模式 | 连接通常不经 `dup_mmap`，写者要从 `mmap/brk/mprotect/pthread_create` 路径找 |
| 停掉读取后连接无变化 | 主导因素不是这把锁：可能是 CPU 占用、其他 rwsem 或 fork 税 |
| perf 调用链没有 mmap_lock | `rwsem` 可能是其他锁，不能归因到 PSS 读取 |

误判边界：

- 进程模式读普通 backend 不影响 postmaster 的 fork；线程模式所有 tid 同一
  mm，读哪个 tid 都影响全实例，不存在"换目标规避"。
- 即使没有地址空间写者，`smaps_account` 长时间占 CPU 也会抬高连接延迟，
  但不会表现为 rwsem 等待。
- 线程模式连接慢的写者不一定是 mmap_lock；必须以 perf 调用链落到具体锁。

## Slab 增长与内核对象泄漏（dentry/inode，区别于 fd 泄漏）

- /proc/meminfo 三值：**Slab**（总量）= SReclaimable + SUnreclaim
  - **SReclaimable**：可回收 slab（dentry/inode 缓存主体）——高但能回收=正常
    （元数据页缓存），压力大时 kswapd 会回收
  - **SUnreclaim**：不可回收 slab（内核对象，无法释放）——**单调增长不回落 =
    泄漏**（dentry/inode 泄漏典型，也有网络/文件系统结构泄漏）
- 与 fd 泄漏的区别（关键分诊）：`file-descriptors.md` 的 fd 泄漏 = 进程没关
  描述符（fd 表涨）；**slab 泄漏 = fd 关了但内核对象没释放**（引用计数漏减，
  dentry/inode 残留）——fd 数不涨而 SUnreclaim 涨，就是这一类
- 判读现场：`cat /proc/meminfo | grep -E 'Slab|SReclaim|SUnreclaim'` 多时点
  采样看 SUnreclaim 斜率；`slabtop -s c` 或 `cat /proc/slabinfo` 定位具体
  对象类（dentry/inode/xfs_inode 等）

## NUMA 拓扑与平衡（AWR NUMA 三表）

多路机的内存分节点，**跨节点访问 = 远程内存，延迟 1.5~2×、走 UPI/QPI 互联**
——AWR 的 NUMA 三表（节点拓扑 / numastat 平衡 / 每节点 MemTotal-Free）就是
判 DB 内存布局是否健康的一手证据。

**numastat 计数器语义**（渲染 drivers/base/node.c:572-582 `node_read_numastat`；
计数点 mm/page_alloc.c:3193-3198 分配时 `__count_numa_event`）：

| 计数器 | 语义 |
|---|---|
| numa_hit | 任务在本节点分配内存成功（按偏好） |
| numa_miss | 任务**想**在本节点分配，实际落到**别的**节点 |
| numa_foreign | 别的节点的任务分配到**本**节点来了（=别的节点的 miss 落到这） |
| interleave_hit | interleave 策略在本节点命中 |
| local_node | 本节点任务分配在本节点（本地） |
| other_node | 本节点任务分配在**别的**节点（远程） |

**Local Ratio = local_node/(local_node+other_node)**——本节点任务的本地分配占比。
判读线：

- **≥95% 健康**；**<90% 且 miss/foreign 持续涨 = 失衡**：该节点的任务大面积
  用远程内存，远程延迟放大 + 互联带宽被挤占
- **失衡的方向（关键）**：local 低 + MemFree 也低 = 本节点内存不够用（
  shared_buffers 太大或单节点绑死，任务被迫溢出）；local 低 + MemFree 不低
  = **内存布局错配**（shared_buffers 跨节点 interleave，但线程绑单节点跑，
  读另一半必远程——最常见）
- **env-M 实例实测（2026-10-26 报告）**：Node0 local 40.23M / other 6.47M
  = **86.15%**，Node1 99.60%——Node0 失衡，13.85% 远程访问；MemFree
  Node0 14GB > Node1 9.4GB，方向指向"布局错配"而非"内存不足"

**排查与处置（非源码结论，操作层；一律走内核内建路径，不依赖 numactl 包）**：

1. **判读优先用 AWR 已采的 NUMA 三表**（numastat 数据 = `/sys/devices/system/
   node/node*/numastat` 内核渲染，不依赖 numactl）；node 拓扑与距离矩阵：
   `/sys/devices/system/node/node*/cpulist` + `/sys/devices/system/node/node*/distance`
2. `cat /proc/<postmaster>/numa_maps`（内核内建）看 shared_buffers 大段落
   在哪个节点
3. shared_buffers 跨节点时：`numactl --interleave=all` 启动 DB 让缓冲均匀落地
   （**若装了 numactl**），或确认线程亲和（taskset/cpuset）与内存节点一致——
   numactl 是 numactl 包，未装时上述 /sys、/proc 路径全可替代
4. 内核自动迁移 `zone_reclaim_mode`/`numa_balancing` 会引入迁移抖动，DB
   场景多关自动、手工定布局。**实测更正（2026-11-04）**：3.10.0-1160.el7
   NUMA 平衡在跑（env-E 判例实测 do_numa_page/migrate_misplaced_page 栈），
   早期"3.10 无 numa_balancing"注记作废——两口径以此为准统一

## 内存构成全景：meminfo 逐键判读（"哪里异常"对号表）

> 先定性后处置，**不预设结论**——每行异常有各自的去向，大页只是"页表肥大"
> 这一个分支的处置。口径全部出自 fs/proc/meminfo.c（同来源锚）；采集现状
> 见文末缺口。

| 键 | 是什么 | 何时可疑 | 下一步 |
|---|---|---|---|
| MemAvailable | 可用水位（非 free，见上节） | ≤10%/20% | P7 水位链 |
| Buffers/Cached | 页缓存（DB=双缓存结构，见下文专节） | Cached 高但读仍走物理 IO | buffer-manager 命中率对账 |
| Active(file) / Inactive(file) | 页缓存冷热两链（近似 LRU 新旧代） | Cached 大但 Inactive(file) 占比小=热集大，压力下**可回收余量小**；只涨不降=工作集真在长 | 与 Cached 对账；压力窗看 pgsteal 来源 |
| Active(anon) / Inactive(anon) | 匿名页冷热两链 | 同上口径；注意 anon 的回收**只有换出一条路**（无 swap 则整类不可回收） | 换页链（P7） |
| Unevictable | 不可回收驻留（mlock/特殊映射） | 存在量可观即永久挤压 | 找 mlock 持有者（`/proc/<pid>/smaps` grep locked） |
| SwapCached / SwapTotal | 换页与换出缓存 | pswpout 持续>0 | P7 回收链 |
| AnonPages | 进程私有匿名页（堆/jemalloc/线程栈） | 持续涨且 DB 上下文同步涨=真消费；DB 侧不涨=库外进程 | 对 Database Memory / Max Session Memory 对账；库外→进程 RSS 榜 |
| Shmem | 共享内存（含 tmpfs） | 超出 DB 共享区应有量 | `df -h /dev/shm`、`ipcs -m` 找 tmpfs/SysV 挂账 |
| SReclaimable | 可回收 slab（dentry/inode 缓存） | 大而无妨（压力下自动回收，已计入 Available） | 与 SUnreclaim 分开看，别合并判 |
| SUnreclaim | 不可回收 slab | **持续涨=内核对象泄漏** | `slabtop` 定对象；见下文 Slab 泄漏节 |
| KernelStack | 每线程一份内核栈 | 线程数巨大时线性放大（万线程=百 MB 量级；单份大小=THREAD_SIZE，按内核版本⚓） | 对线程数（`ps -eLf` 计数 / db_proc Threads） |
| PageTables | 页表 | 超"活跃映射量/512"应有量；GB 级+未用大页 | 上文页表节（fork 税链） |
| Committed_AS / CommitLimit | 已承诺分配 vs 限额 | overcommit_memory=2 时比值逼近 1 → 新分配被拒（库内 OOM 报错的库外成因之一） | `cat /proc/sys/vm/overcommit_*`；=0 时该比值仅记账 |
| VmallocUsed | vmalloc 区（模块/大块内核分配） | 异常增长 | `/proc/vmallocinfo` 按调用者聚合 |
| HugePages_Total/Free/Rsvd | 大页预留与用量 | Reserved 高而 Free/Rsvd 恒定=**预留浪费（白占内存）** | 校 `vm.nr_hugepages` 与实际用量 |

进程级三键（主进程 `/proc/<pid>/status`）：**VmRSS** 对 DB 上下文之和做差——
差值大=非上下文消费（库自身结构/分配器碎片/库外借宿）；**VmPTE** 见页表节；
**VmSwap** 显著=主进程被换出（数据库主进程被换出本身即事故级异常，先查
swap 诱因再谈别的）。

### 构成 × 水位联动（判读主链，机制详见"水位线/kswapd"两节）

可回收性从高到低 ≈ 干净 Inactive(file) → SReclaimable → 脏页（先写回）→
anon（有 swap 才可能）→ **不可回收**（SUnreclaim、Unevictable、无 swap 时的
全部 anon、PageTables 等结构性开销）。据此三问：

1. **涨的类可回收吗？**——涨 Cached/SReclaimable 而水位稳、无换页=正常缓存
   增长，不处置；涨 SUnreclaim/Shmem 锁定/Unevictable=水位迟早破，提前挂账
2. **水位将破时谁挡路？**——pgscan 高而 pgsteal 低=回收空转，此时占量大且
   不可回收的那一类就是异常类（联动 per-min 的 pgscan/pgsteal/pswpin/pswpout）
3. **到 OOM 时谁幸存？**——被 kill 前回收不动的那块=结构性超额（无 swap 的
   anon / SUnreclaim 泄漏 / Committed_AS 顶死 CommitLimit）

跨表对账：per-min 回收计数 × meminfo 构成 × 水位三线（/proc/zoneinfo 的
min/low/high）——**三源同向才定论**，单看"内存用了多少"不构成判断。

★采集与渲染现状（2026-11-04 三轮核实终版）：采集层全量 `cat /proc/meminfo`
+ `/proc/zoneinfo`（水位）+ buddyinfo（碎片）+ postmaster 的
`/proc/<pid>/status`（VmSize/VmRSS/Threads/cpuset/上下文切换，db_proc 段）。
渲染已覆盖：OS Memory Usage 表 20 键（含 PageTables/LRU 四链/Slab 两半/
Mapped/Dirty）、zone 水位/碎片表、postmaster 进程段。真缺口收敛为两条：
①渲染缺 6 键——KernelStack/AnonPages/Committed_AS/Unevictable/AnonHugePages/
VmallocUsed（数据已在采集包，渲染侧补齐即可）；②进程级 VmPTE/VmSwap 未采
（db_proc 的 awk 补两个匹配即得；诊断 fork 税/主进程被换出前手工
`grep -E 'VmPTE|VmSwap' /proc/<主pid>/status`）。

⚠核实教训（两次误判后立此存照）：判"报告缺不缺某指标"，必须**先把报告
全量提取再 diff**（枚举渲染键 `>Key<`、section 标题、zone 表行），不许拿
局部 grep 的"没搜到"直接下"没采集"结论——本节曾先后误判"meminfo 只采
4 键""zoneinfo/进程级未采集"（grep 形态错/没查就断），2026-11-04 更正。

## 判读速查（现象 → 命令 → 机制）

| 现象 | 命令 | 机制指向 |
|---|---|---|
| MemAvailable 低但无换页 | `vmstat 1` si/so；`cat /proc/vmstat \| grep -E 'pswpin\|pswpout'` | 页缓存挤占，kswapd 在工作；先核 DB 内存配比（`parameters.md` 组 5） |
| si/so 持续 >0 | `vmstat 1`；`smem -rk` 找匿名页大户 | 匿名压力实证；swappiness 与容量核算 |
| 分配卡顿尖峰（无 DB 等待事件） | `ps -eo stat,pid \| grep ^D`；核 min_free_kbytes | LOW 之下直接回收同步卡（水位线节） |
| dmesg "Out of memory: Killed process" | `dmesg -T \| grep -i oom`；`journalctl -k` | OOM 全链路节；对照 dump_tasks 表找谁吃内存；VastBase 联动 `log-analysis.md` |
| kswapd 长期吃 CPU | `top -H` | 回收跟不上分配；先减压力源 |
| workingset_refault 涨 | `grep workingset /proc/vmstat` | 页缓存容量 < 工作集（workingset.c:546） |
| NUMA Local Ratio 低 | `cat /proc/<pid>/numa_maps`；`/sys/devices/system/node/node*/`（numactl 未装也可） | NUMA 节：local/(local+other)<90% 失衡，分"内存不足 vs 布局错配" |
| /dev/shm 满（ORA-00845 类） | `df -h -t tmpfs`；`grep Shmem /proc/meminfo` | POSIX shm 吃该挂载 size；SysV 走内部实例、上限=kernel.shmall（本文件 tmpfs 节） |
| 大页疑虑（SGA/共享内存） | `grep -i huge /proc/meminfo` | 显式大页看 HugePages_* 行（预留制）；THP 看 AnonHugePages——两套账别混（本文件大页节） |
| 读 PSS 慢 / 监控自身 sys 高 | `cat /proc/<pid>/smaps_rollup`；对照 `grep -E 'VmPTE|VmRSS' /proc/<pid>/status` | 页表走查 O(PTE 页数)，持 mmap_lock 读锁（仅 VMA 间可让路；本文件 PSS 节） |
| 大页表实例上 fork 停顿 | 核对是否有监控轮询 smaps_rollup/smem | 进程模式：读锁阻塞 `dup_mmap` 写锁；线程模式：阻塞 `mmap/brk/pthread_create`；单 VMA 内不让路（PSS 节 + cpu-sys-high fork 税） |
| 线程多时 PSS 读数变慢 | 核对采集是否遍历 `/proc/<tid>/smaps_rollup`（tid 即线程） | PSS 是 per-mm：按 tid 读=N 次同一 mm 全走查（PSS 节线程小节） |

## 常见错误

| 错误 | 为什么错 | 纠正 |
|---|---|---|
| 看 free 列判余量 | 低水位保留不可用 | 看 MemAvailable（meminfo.c:56 估算口径） |
| swap used > 0 当故障 | 历史换出残留也算 | 看 si/so 速率（活跃换页才是） |
| swappiness=0 当禁 swap | 比例模型保底+版本特例（vmscan.c:2388-2420） | 容量核算才是根治；1~10 是权衡惯例 |
| OOM 只看被杀进程 | 受害者是打分最高者，不一定是元凶 | dump_tasks 全表 + 总账核算（DB 配比） |
| 53200 与 OOM kill 混为一谈 | DB 限额拦截 vs OS 物理耗尽，两层闸门 | 先分层再定责（operator-memory.md / 本文件） |
| buff/cache 高当内存不足 | 绝大部分是可回收页缓存/SReclaimable | 看 MemAvailable 与回收速率 |
| 以为多个 tmpfs 共用 /dev/shm 配额 | 每挂载=独立实例独立上限（fill_super "per tmpfs instance"） | 各看各 df；全局看 Shmem 总账 |
| 拿 /dev/shm size 判 SysV shm 上限 | SysV 走内核内部实例（不限 blocks），上限=kernel.shmall | `ipcs -m` 总页数对 shmall 核 |
| 把 AnonHugePages 当显式大页用量 | 那是 THP（透明合并）的账；显式大页在 HugePages_* 行 | 两套分开对账（meminfo.c:142-148 vs :173） |
| nr_hugepages 运行时写入即足额 | 碎片化会分不满（set_max_huge_pages 逐页要连续物理页） | 核对回显值；关键机器 grub 启动预留 |
| VastBase 侧找 huge_pages GUC | OG 的 GUC 叫 enable_huge_pages，huge_page_size 单位=BLCKSZ 块数 | sysv_shmem.cpp:82 实锚 |
| 秒级轮询 smaps_rollup 看 PSS | 每次读都全页表走查并持 mmap_lock，GB 级页表=秒级持锁 | 常规监控读 status 计数；PSS 分钟级采样（本文件 PSS 节） |
| 把 PSS 当精确账本 | mapcount 为无 folio 锁快照，数值会抖 | 看趋势与量级，不按单次差异判泄漏 |
| 按线程读 PSS 再汇总 | 所有线程共享同一 mm，每个 tid 都会重走一遍页表，结果还相同 | 每个进程读一次；线程栈已包含在该 mm 中 |

## 版本注记

- 基线 7.1-rc4 精读；生产 **env-A = 3.10.0-1160**（CentOS 7）：无 oom_reaper
  （4.5+）、get_scan_count 是旧模型、无 PSI 内存项（4.20+）、THP 有但
  defrag 行为老——水位线/kswapd/OOM 打分框架跨版本成立
- oom_score_adj 自 2.6.36；memcg 独立 swappiness 需 memcg 开启
- 2026-12-03 新增 PSS 节：7.1-rc4 源码精读；**3.10.108 源码核实无
  smaps_rollup**（v3.10.108 task_mmu.c 全文 grep 为 0，PSS 计算在
  :470-492，smaps 仅 m_start down_read mmap_sem），CentOS 7 环境只能读
  smaps；smaps_account 在 4.14/4.19/5.10 源码中均存在（同名函数对照），
  perf 命中该符号即可排除 3.10；开发机（kernel 6.6） 抽样仅用于代价数量级，不作精确基准
- 2026-12-02 新增 tmpfs errno 判定节：**3.10.108 与 7.1-rc4 双内核实取
  对账同构**（ENOSPC=size 配额/vm 记账两线+ENOMEM=页分配），OG 侧
  pgstat.cpp 报文行号为 6.0.0 树；同日实判例回填（2026-11-29 客户 HIS：
  2G tmpfs 用 76M 报 146 条 ENOSPC，监控 du + pglog 双证据定论为
  overcommit 记账顶穿——初版把"默认 tmpfs 不走 vm 记账"写反，
  当日复核纠正：普通 open() 文件就带 NORESERVE）

## 来源

- 内核源码基线 `<linux-7.1-rc4-src>`（7.1-rc4）精读（2026-10-25）：
- 三次补读（2026-11-23，显式大页，全清单对账发现 THP 有/hugetlb 无的缺口）：
  fs/proc/meminfo.c:142-148,173（188 行验证）、mm/hugetlb.c:3746,4063,4533-4552
  （7324 行验证，v7.1-rc4 镜像）；VastBase 侧 enable_huge_pages/huge_page_size=
  sysv_shmem.cpp:82-118（openGauss 6.0.0 树）
- PSS/smaps 补读（2026-12-03，v7.1-rc4 镜像 plain 抓取）：
  fs/proc/task_mmu.c:71-82（VmPTE 计数器）、151-170（smaps 强制
  mmap_lock）、275-341（m_start/m_stop）、841-989（PSS 定点与摊分）、
  992-1133（pte_hole/swap/PTE 记账）、1240-1324（THP/hugetlb 与
  smap_gather_stats）、1397-1517（rollup 主循环与让路）、1532-1559
  （打开与权限）；mm/pagewalk.c:96-183（PMD 层；smaps 未注册 pte_entry，
  不走 :61-94 的通用 PTE 走查）、437-465,474-531,746-764（walk_lock
  断言与主循环）；mm/shmem.c:997-1021,
  1030-1053（shmem_partial_swap_usage / shmem_swap_usage）；
  mm/swapfile.c:1929-1949（swp_swapcount）；线程共享 mm 与 exec 等待：
  fs/proc/base.c:837-857（proc_mem_open）、kernel/fork.c:1369-1382
  （get_task_mm）、1401（mm_access 取 exec_update_lock）、1582-1593
  （CLONE_VM 共享 oldmm）、fs/exec.c:834-850,1283-1285
  （exec_mmap 持写锁）；线程级归因：fs/proc/array.c:493-506,612
  （startstack 为 mm 级、esp 仅 core dump 可读）、fs/proc/base.c:675-697
  （/proc/<tid>/syscall 的 sp）；连接 fork 与读锁互斥：mm/mmap.c:1739
  （dup_mmap 取 mmap_write_lock）、:1840（copy_page_range）、
  include/linux/mmap_lock.h:11-18（mmap_lock 由 rwsem 实现）
- 3.10 对照（2026-12-03，v3.10.108 stable 树）：
  fs/proc/task_mmu.c 无 smaps_rollup（grep 计数 0），PSS 计算 :470-492，
  smaps 锁点 :176；存于 `version-variants/task_mmu_v3.10.c`
- PSS 代价量级抽样（2026-12-03，开发机 WSL2（kernel 6.6））：
  匿名映射每 2MB 触 1 页，16GB/VmPTE 32.9MB→8.2ms、64GB/VmPTE
  131MB→约 30ms（5 次读均值）；仅量级参照
- 二次补读（2026-11-23，tmpfs 多实例）：mm/shmem.c:46,147-149,164,5436 +
  shmem_fill_super（SB_KERNMOUNT 分支与 "per tmpfs instance / internal
  instance is left unlimited" 注释，6019 行验证）、ipc/shm.c:113,721-722
  （v7.1-rc4 镜像，kernel.org plain 抓取）
- 二次补读（2026-10-27，NUMA 节）：drivers/base/node.c:572-582
  （node_read_numastat 六计数器渲染）、mm/page_alloc.c:3193-3198
  （NUMA_HIT/MISS/FOREIGN 分配计数）、include/linux/vmstat.h:240-248
  （__count_numa_event）；env-M 实例 awrrpt NUMA 表实测（Node0 86.15% vs
  Node1 99.60% Local Ratio）
  fs/proc/meminfo.c:56-62,108-109、include/linux/mmzone.h:796-799、
  mm/page_alloc.c:268,6441、mm/vmscan.c:201,244-248,2388-2420,7108,7438,7638、
  mm/oom_kill.c:58,191-199,339,362,413-422,508-511、
  include/uapi/linux/oom.h:6-19、mm/workingset.c:491,538,546、
  mm/huge_memory.c:59；补锚：mm/memcontrol-v1.c:1988（memory.swappiness
  write 侧，v1 专属）
- 生产内核版本实测：env-A uname -r（2026-10-25）
- cgroup v2 swappiness 网络取证（2026-11-05，raw.githubusercontent.com
  torvalds/linux master 抓取，本机无内核源码树）：
  mm/swap.h（mem_cgroup_swappiness：v1 才读 per-memcg 值）、
  mm/memcontrol.c（v2 memory_files[] 无 swappiness）、
  mm/memcontrol-v1.c（swappiness 只在 mem_cgroup_legacy_files）、
  include/linux/memcontrol.h（字段圈 CONFIG_MEMCG_V1）、
  Documentation/admin-guide/cgroup-v2.rst（memory.reclaim swappiness= 键；
  v6.10/v6.6/v6.1 无此键、v6.11 起有，文档与 mm/memcontrol.c 代码双侧比对：
  v6.11 起才有 MEMORY_RECLAIM_SWAPPINESS 解析项）——
  https://raw.githubusercontent.com/torvalds/linux/master/mm/swap.h 、
  https://raw.githubusercontent.com/torvalds/linux/master/Documentation/admin-guide/cgroup-v2.rst
- 《Linux 性能优化实战》内存篇作主题框架参照（口径以源码为准）

## 知识网

本节点的关系与导航路径见 `../KNOWLEDGE-GRAPH.md`；互喂边：双缓存→`buffer-manager.md`、
脏页回写→`io-storage.md`、fsync 闸门→`commit-sync-events.md`、OOM 联动→
`log-analysis.md`、53200 分层→`operator-memory.md`、配比核算→`parameters.md`。
