# du 语义与监控陷阱（隐藏文件/硬链接/幽灵文件/口径对齐）

> 服务分类：linux（磁盘/内存监控口径）；典型场景：tmpfs/pg_stat_tmp 类
> 目录监控脚本用 du+ls 对账——两者各有一个盲区，互不覆盖（2026-12-02
> pg_stat_tmp 案场的监控脚本 `du -sh`+`ls -l` 组合即为互盲实例）

## 概述

du 走 fts 遍历整棵树（coreutils src/du.c:743 xfts_open），`process_file`
（:543）逐项累加，**全程没有点文件过滤**——隐藏文件/隐藏目录照计。
唯一的三种排除：①`--exclude`/`-X` 显式模式（:575 excluded_file_name）
②`-x` 跨文件系统（:602 FTS_XDEV）③硬链接去重（:608 hash_ins，
同 inode 只计一次，`-l` 才全计）。`ls` 不带 `-a` 只是**不显示**点条目，
不代表不存在——所以"du 大、ls 小"先想隐藏文件。

## 四个盲区（监控对账必读）

1. **隐藏文件**：du 计、ls 不带 -a 不显。监控脚本里 `ls -l` 输出"目录里
   只有 pgstat.stat"不能证明没有别的东西在占空间——用 `ls -la` 对账
2. **硬链接去重**：同 inode 只计一次（du.c:608）——多硬链接场景 du -sh
   合计可能低于各目录相加；要全计用 `-l`（--count-links）
3. **★已删除仍打开（open-unlinked 幽灵文件）**：进程持有 fd 时 unlink
   文件，目录项消失（du 从此看不见），但块仍占着、df/内核配额照算——
   **"df 满、du 未满"的经典指纹**。tmpfs 上同样成立（shmem 页在文件
   关闭前不释放）。找 ghost：`lsof +L1`（deleted 状态）或扫
   /proc/*/fd → deleted 链接；处置=重启持有进程或让业务关 fd
4. **口径差**：du 默认按 `st_blocks`（512B 扇区，单文件最小一页 4K）；
   `--apparent-size`/`-b` 才是字节数。**内核 tmpfs 配额（sbinfo
   max_blocks）按块记——监控对账用默认 du，别用 -b**（数字会对不上）

另两条常用位：`-s` 只报总和（不展开子目录行）；**不加 `-x` 会跨
文件系统**——监控目录下若嵌套挂载（如 /stat_tmp 里再挂 tmpfs），
du 会把子挂载计入，建议监控固定目录时 `du -sxh`。

## 本案场互盲矩阵（2026-11-29 pg_stat_tmp 案场）

监控脚本 `du -sh` + `ls -l`：

| 真相 | du -sh | ls -l |
|---|---|---|
| 普通文件 | ✅ | ✅ |
| 隐藏文件 | ✅ 计入 | ❌ 不显 |
| 幽灵文件（已删仍开） | ❌ 看不见 | ❌ 看不见 |
| 跨挂载占用 | ❌/✅ 视 -x | ❌ |

完整对账三件套：`du -sxh` + `ls -la` + `lsof +L1`。
（该案场最终定论为 vm 记账顶穿，见 `memory.md` tmpfs errno 节——
监控脚本本身的两处互盲没影响定性，但换一种成因就会漏判）

## 版本注记

- 2026-12-02 立，依据 coreutils master `src/du.c`（GitHub raw 实取，
  process_file :543、排除逻辑 :575/:602/:608）；fts 侧（gnulib lib/fts.c）
  无按名过滤点文件的逻辑——du 对隐藏文件的行为由 du.c 不过滤+fts 全遍历
  共同保证；CentOS 7 的 coreutils 8.22 同构〔推断：该逻辑多年未变〕
- lsof +L1 的输出在无权限扫全进程时只显自己——生产以 root 跑

## 来源

- coreutils master src/du.c（2026-12-02 实取精读）：:543 process_file、
  :575 exclude、:602 FTS_XDEV、:608 硬链接 hash_ins 去重、:743 xfts_open
- 实判例：2026-11-29 客户 HIS pg_stat_tmp 监控脚本（du -sh+ls -l 互盲，
  /home/vastbase/pg_stat_tmp_monitor.sh）

## 知识网

本节点的关系与导航路径见 `../KNOWLEDGE-GRAPH.md`。
