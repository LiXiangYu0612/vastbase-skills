# VastBase/openGauss 优化器高级特性深度分析 - SMP限制、Hint使用、Rewrite Rule

> 源码版本: openGauss-server-v6.0.0  
> 学习目标: 掌握SMP限制条件、Hint使用技能、Rewrite Rule配置

---

## 目录

### 第一部分: SMP (Symmetric Multi-Processing) 并行执行限制条件
- [1. SMP架构概述](#1-smp架构概述)
- [2. SMP启用条件](#2-smp启用条件)
- [3. SMP禁用场景](#3-smp禁用场景)
- [4. SMP限制条件完整列表](#4-smp限制条件完整列表)

### 第二部分: Hint (查询提示) 使用指南
- [5. Hint系统架构](#5-hint系统架构)
- [6. Hint类型详解](#6-hint类型详解)
- [7. Hint实战案例: SMP计划下的Hint生效语义与验证](#7-hint实战案例-smp计划下的hint生效语义与验证)

### 第三部分: Rewrite Rule (查询重写规则)
*(原文8~10节在500行截断处丢失,未单独重建;改写规则的GUC位表/REWRITE约束Hint/双门验证方法已并入第7节7.5)*

---

## 第一部分: SMP (Symmetric Multi-Processing) 并行执行限制条件

### 1. SMP架构概述

**SMP定义**:
SMP (Symmetric Multi-Processing) 是openGauss的多线程并行执行框架,通过多个线程并行执行查询来提高性能。

**核心数据结构**:

```cpp
// src/include/optimizer/stream_cost.h:53-57 — SMP描述符
typedef struct ParallelDesc {
    int consumerDop;          /* DOP of consumer side. */
    int producerDop;          /* DOP of producer side. */
    SmpStreamType distriType; /* Tag the data distribution type. */
} ParallelDesc;

// src/include/optimizer/stream_cost.h:25-34 — 流类型 (流算子语义层)
typedef enum {
    STREAM_GATHER = 0,
    STREAM_BROADCAST,
    STREAM_REDISTRIBUTE,
    STREAM_ROUNDROBIN,
    STREAM_HYBRID,
    STREAM_LOCAL,
    STREAM_NONE
} StreamType;

// src/include/optimizer/stream_cost.h:36-58 — SMP分布类型 (PARALLEL_NONE..LOCAL_ROUNDROBIN,
// 含 REMOTE_SPLIT_DISTRIBUTE/REMOTE_SPLIT_BROADCAST 等, LOCAL_* 为同节点内线程间分发)
typedef enum {
    PARALLEL_NONE = 0,
    REMOTE_DISTRIBUTE,
    REMOTE_DIRECT_DISTRIBUTE,
    REMOTE_SPLIT_DISTRIBUTE,
    REMOTE_BROADCAST,
    REMOTE_SPLIT_BROADCAST,
    REMOTE_HYBRID,
    ...,
    LOCAL_DISTRIBUTE,
    LOCAL_BROADCAST,
    LOCAL_ROUNDROBIN
} SmpStreamType;

// SMP上下文: 无名为 OptimizerContext 的结构体, 实体为 knl_u_optimizer_context
// (src/include/knl/knl_session.h:322-412, 会话内经 u_sess->opt_cxt 访问, knl_session.h:3077)
// 相关字段: int query_dop (knl_session.h:359) / bool smp_enabled (362) /
//           double smp_thread_cost (364) / int max_query_dop (371)
```

**SMP执行流程**:

```
1. 查询解析与优化
   ↓
2. 检查SMP是否可用 (set_default_stream, 见下)
   ↓
3. 生成并行路径 (考虑SMP代价)
   ↓
4. 选择最优并行计划
   ↓
5. 创建执行计划 (包含Stream节点进行数据重分布)
   ↓
6. 执行器启动多个线程
   ↓
7. 线程间通过Stream节点交换数据
   ↓
8. 收集结果并返回
```

---

### 2. SMP启用条件

**全局配置参数** (6.0.0 树内 SMP 相关 GUC 只有 query_dop):

```sql
-- 查询并行度 (唯一入口)
-- 注册: guc_sql.cpp:2268, PGC_USERSET, 默认 1
-- 范围: 单机 1..64; 集群 -64..64 (负值=动态SMP, 见09篇; MAX_QUERY_DOP=64, miscadmin.h:394)
SET query_dop = 4;
SHOW query_dop;
```

注: 树内不存在 enable_smp / smp_thread_count / max_smp_thread_count / smp_thread_cost /
min_parallel_table_scan_size / min_parallel_index_scan_size / max_parallel_workers_per_gather
这些 GUC (全文 grep 无注册)。smp_thread_cost 是内部宏 DEFAULT_SMP_THREAD_COST=1000
(src/include/optimizer/cost.h:53), 非 GUC; 动态SMP上限由 query_dop 负值经
parse_query_dop/AssignQueryDop 钩子写 u_sess->opt_cxt.max_query_dop (guc_sql.cpp:3285-3371)。

**自动启用SMP的条件**:

```cpp
// src/gausskernel/optimizer/plan/streamplan_single.cpp:76-95 — set_default_stream
// (树内不存在 check_smp_available 函数; 实际门控是下面这一个条件表达式)
// 在进入规划前调用: postgres.cpp:2789 与 pgxcplan_single.cpp:117
u_sess->opt_cxt.is_stream = (u_sess->opt_cxt.query_dop > 1 &&
                             u_sess->opt_cxt.smp_enabled &&
                             u_sess->stream_cxt.global_obj == NULL);
u_sess->opt_cxt.is_stream_support = u_sess->opt_cxt.is_stream;
// query_dop > 1 才并行; smp_enabled 在会话初始化置 true (knl_session.cpp:233);
// 外层查询已建流对象 (global_obj != NULL) 时内层不再并行
```

---

### 3. SMP禁用场景

**场景1: 事务中的查询**

```sql
BEGIN;
-- 以下查询不会使用SMP
SELECT * FROM large_table;
COMMIT;

-- 原因: 事务中需要保证事务隔离性和一致性,SMP线程间协调复杂
```

**场景2: INSERT/UPDATE/DELETE中的子查询**

```sql
-- 不使用SMP
INSERT INTO small_table
SELECT * FROM large_table;

-- 原因: DML操作的子查询禁用SMP,避免数据一致性问题
```

**场景3: 递归CTE (WITH RECURSIVE)**

```sql
-- 不使用SMP
WITH RECURSIVE cte AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM cte WHERE n < 100
)
SELECT * FROM cte;

-- 原因: 递归查询的迭代特性不适合并行
```

**场景4: 游标查询**

```sql
BEGIN;
DECLARE cur CURSOR FOR SELECT * FROM large_table;
FETCH 10 FROM cur;
COMMIT;

-- 原因: 游标需要保持状态,并行会破坏状态管理
```

**场景5: 带有volatile函数的查询**

```sql
-- 不使用SMP
SELECT *, random() FROM large_table;

-- 原因: volatile函数在并行环境下执行顺序不确定
```

---

### 4. SMP限制条件完整列表

#### 4.1 系统级限制

```sql
-- 1. 查询并行度 (树内唯一的 SMP 开关/并行度参数, 不存在 enable_smp)
-- 参数: query_dop (guc_sql.cpp:2268)
-- 默认: 1
-- 范围: 单机 1..64, 集群 -64..64 (MAX_QUERY_DOP=64, miscadmin.h:394)
-- 说明: query_dop > 1 才会使用SMP; 负值为动态SMP (见09篇)
SHOW query_dop;
```

注: 原档案列出的 enable_smp / max_smp_thread_count / smp_thread_count /
smp_thread_cost 四个参数在 6.0.0 树内均无注册, 已删; smp 线程成本是内部宏
DEFAULT_SMP_THREAD_COST=1000 (src/include/optimizer/cost.h:53), 不可 SET。

#### 4.2 表级限制

```sql
-- 注: 树内不存在 min_parallel_table_scan_size / min_parallel_index_scan_size
-- 这两个参数 (6.0.0 未引入 PG 的按表大小并行门控), 已删。
-- 表小不值得并行由代价模型与 smp_thread_cost 隐式裁决, 无独立硬阈值参数。
```

#### 4.3 查询级限制

**限制1: 事务中的查询**

```sql
-- 限制条件
BEGIN;
SELECT * FROM large_table;  -- 不使用SMP
COMMIT;

-- 源码检查
// 修正说明: 原档案"planner.cpp 中 IsTransactionBlock 置 smp_enabled=false"在 6.0.0 树内
// 不存在 (optimizer 全目录 grep IsTransactionBlock 无命中, smp_enabled 置 false 的全部
// 站点见下)。事务块禁用SMP在当前树内无源码门控支撑, 该场景条目按原文存疑保留。
```

**限制2: DML中的子查询**

```sql
-- 限制条件
INSERT INTO t1 SELECT * FROM large_table;  -- 子查询不使用SMP
UPDATE t1 SET col = (SELECT AVG(col) FROM large_table);
DELETE FROM t1 WHERE id IN (SELECT id FROM large_table);

-- 源码检查
// src/gausskernel/optimizer/commands/copy.cpp:2590-2604 — 仅覆盖 COPY (SELECT) 的规划
bool old_smp_enabled = u_sess->opt_cxt.smp_enabled;
u_sess->opt_cxt.smp_enabled = false;  // COPY 查询规划期强制禁用
// ... planner(query, 0, NULL) (PG_TRY/PG_CATCH 内外均恢复)
u_sess->opt_cxt.smp_enabled = old_smp_enabled;
// 注: INSERT/UPDATE/DELETE 的 SELECT 部分无对应的 smp_enabled 关闭站点
```

**限制3: 递归查询**

```sql
-- 限制条件
WITH RECURSIVE cte AS (...)
SELECT * FROM cte;  -- 不使用SMP

-- 源码检查
// src/gausskernel/optimizer/prep/prepunion.cpp:151-171
if (root->hasRecursion) {
    /*
     * For distributed with-recursive processing we currently disable the SMP
     */
    int saved_query_dop = u_sess->opt_cxt.query_dop;
    ...
    if (STREAM_RECURSIVECTE_SUPPORTED) {
        u_sess->opt_cxt.query_dop = 1;   // 临时压回串行, 规划完恢复
    }
    ...
}
// 修正说明: 原档案写的 "u_sess->opt_cxt.smp_enabled = false" 与源码不符,
// 实际动作是把 query_dop 临时压到 1 (递归联合支持流时), 不是关 smp_enabled
```

**限制4: 游标查询**

```sql
-- 限制条件
DECLARE cur CURSOR FOR SELECT * FROM large_table;  -- 不使用SMP

-- 原因: 游标需要保持状态,并行会破坏状态管理
```

**限制5: 带有volatile函数的查询**

```sql
-- 限制条件
SELECT *, random(), now() FROM large_table;  -- 不使用SMP

-- 原因: volatile函数执行顺序不确定
```

**限制6: FOR UPDATE/SHARE查询**

```sql
-- 限制条件
SELECT * FROM large_table FOR UPDATE;  -- 不使用SMP

-- 原因: 行锁需要顺序获取
```

#### 4.4 节点级限制

**限制1: Stream节点数量**

```sql
-- 修正说明: 原档案的 max_stream_num 参数及 streamplan_utils.cpp 中的节点计数门控
-- 在 6.0.0 树内均不存在 (无该 GUC 注册, 文件内无对应检查), 本条按原文存疑保留;
-- 树内控制流层数的真实机制是 stream 层级与代价 (stream_cost.cpp), 无独立数量硬阈值。
```

**限制2: JOIN数量**

```sql
-- 限制条件: JOIN过多时禁用SMP
-- 修正说明: 树内不存在 max_join_num 参数 (原文"无限制"的判断正确, 但该参数名系虚构, 已删);
-- 复杂多表JOIN的效果是Stream节点与代价随层数增长, 由代价层隐式收敛
```

#### 4.5 资源限制

**限制1: 内存不足**

```sql
-- 限制条件: work_mem不足
-- 说明: 并行执行需要更多内存,work_mem不足时禁用SMP
-- 修正说明: 原档案伪代码 estimated_memory_per_thread * query_dop > work_mem 的检查
-- 在树内不存在同名逻辑, 无法定位; 动态SMP的资源感知见 dynsmp_single.cpp (本文不展开)
```

**限制2: CPU核心数不足**

```sql
-- 限制条件: 可用CPU核心数不足
-- 说明: query_dop不能超过可用CPU核心数
-- 修正说明: 树内不存在 get_available_smp_workers 函数, 原代码块删除;
-- 动态SMP的DOP选择由 query_dop 负值经 AssignQueryDop 写 max_query_dop
-- (guc_sql.cpp:3285-3371) 后由 dynsmp_single.cpp 按资源推导, 见09篇
```

---

## 第二部分: Hint (查询提示) 使用指南

### 5. Hint系统架构

**Hint语法**:

```sql
-- Hint格式
/*+ [HintKeyword] ([HintOptions]) */

-- 示例
SELECT /*+ HashJoin(a b) */ * FROM table1 a JOIN table2 b ON a.id = b.id;
```

**Hint数据结构**:

```cpp
// src/include/parser/parse_hint.h:134-139 — Hint基类 (结构与原文一致)
struct Hint {
    NodeTag type;             /* Hint type */
    List* relnames;           /* relation name list */
    HintKeyword hint_keyword; /* Hint Keyword */
    HintStatus state;         /* hint used state */
};

// src/include/parser/parse_hint.h:117-122 — Hint状态四态
// HINT_STATE_NOTUSED / HINT_STATE_USED / HINT_STATE_DUPLICATION / HINT_STATE_ERROR

// src/include/parser/parse_hint.h:90-113 — Hint关键字枚举 (原文列表与树一致,
// 但漏了末尾两项: HINT_KEYWORD_CHOOSE_ADAPTIVE_GPLAN / HINT_KEYWORD_NO_GPC)
typedef enum HintKeyword {
    HINT_KEYWORD_NESTLOOP = 0,
    HINT_KEYWORD_MERGEJOIN,
    HINT_KEYWORD_HASHJOIN,
    HINT_KEYWORD_LEADING,        // 指定JOIN顺序
    HINT_KEYWORD_ROWS,           // 修正行数估算
    HINT_KEYWORD_BROADCAST,      // 广播分布
    HINT_KEYWORD_REDISTRIBUTE,   // 重分布
    HINT_KEYWORD_BLOCKNAME,      // 块名称
    HINT_KEYWORD_TABLESCAN,      // 扫描方法
    HINT_KEYWORD_INDEXSCAN,
    HINT_KEYWORD_INDEXONLYSCAN,
    HINT_KEYWORD_SKEW,           // 数据倾斜
    HINT_KEYWORD_PREDPUSH,       // 谓词推入
    HINT_KEYWORD_PREDPUSH_SAME_LEVEL,
    HINT_KEYWORD_REWRITE,        // 查询重写规则
    HINT_KEYWORD_GATHER,         // 收集模式
    HINT_KEYWORD_NO_EXPAND,      // 禁止扩展
    HINT_KEYWORD_SET,            // 设置参数
    HINT_KEYWORD_CPLAN,          // 使用自定义计划
    HINT_KEYWORD_GPLAN,          // 使用通用计划
    HINT_KEYWORD_IGNORE,         // 忽略错误
    HINT_KEYWORD_CHOOSE_ADAPTIVE_GPLAN,
    HINT_KEYWORD_NO_GPC,
} HintKeyword;
```

**Hint处理流程**:

```
1. 词法/语法分析
   - 识别注释中的Hint
   ↓
2. Hint解析
   - 解析Hint关键字和参数
   - 验证Hint语法
   ↓
3. Hint转换
   - 将表名转换为Relids
   - 将列名转换为AttrNumber
   ↓
4. Hint应用
   - 在优化器各个阶段应用Hint
   - 记录Hint使用状态
   ↓
5. 执行计划生成
   - 生成符合Hint的计划
   ↓
6. Hint状态报告
   - EXPLAIN中显示Hint使用状态
```

---

### 6. Hint类型详解

#### 6.1 JOIN方法Hint

**语法**:

```sql
-- 强制使用HashJoin
/*+ HashJoin(table1 table2) */

-- 禁止使用NestLoop
/*+ No NestLoop(table1 table2) */
```

**示例**:

```sql
-- 示例1: 强制使用HashJoin
EXPLAIN
SELECT /*+ HashJoin(orders customers) */ *
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id;

-- 计划节选 (连接节点被锁定为Hash Join):
--  id |                operation
-- ----+---------------------------------
--   1 | ->  Hash Join
--   2 |      ->  Seq Scan on orders o
--   3 |      ->  Hash
--   4 |            ->  Seq Scan on customers c
--
-- 括号里写的是这一次连接的两侧表 (别名或表名均可),
-- 只圈定 o JOIN c 这个连接对, 不影响查询里其他连接

-- 示例2: 禁止NestLoop (No前缀 = 负向Hint)
EXPLAIN
SELECT /*+ No NestLoop(orders customers) */ o.order_id, c.customer_name
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
WHERE c.region_id = 'EAST';

-- 哪怕代价模型认定 NestLoop+IndexScan 最便宜, 该连接也被压到 HashJoin/MergeJoin;
-- 机制: No类Hint命中的路径 hint_value 减分, 见 7.1
```

**JOIN方法Hint匹配规则** (hint_gram.y:88 `No_P join_method_hint` 统一支持No前缀, 文法侧仅置 negative=true; parse_hint.cpp 负责匹配):

```cpp
// src/gausskernel/optimizer/path/joinpath.cpp:486 (add_path_hintcheck 内)
// 连接路径生成时按 joinrelids + inner_relids 匹配Hint:
hint = find_specific_join_hint(hstate, joinrelids, inner_path->parent->relids, keyWord);
// 命中后由 pathnode.cpp:1220 set_join_hint 置 HINT_STATE_USED 并给该路径 hint_value 加/减分
// (pathnode.cpp:1236-1246: negative → hint_value--, 否则 hint_value++)
```

- 同一关键字重复写: drop_duplicate_join_hint (parse_hint.cpp:1942) 在转换阶段去重
  (transform_hints parse_hint.cpp:3623 内调用), 状态置 HINT_STATE_DUPLICATION, 不会重复计分;
- 表出现在子查询块内时需用块名限定: 语法为 `/*+ BlockName(块名) */` (hint_gram.y:110
  `BlockName_P '(' IDENT ')'`, 结构 BlockNameHint parse_hint.h:178); 每个查询块只能有一个
  BlockName Hint (重复置 DUPLICATION), 子查询被上提时该 Hint 作废并告警
  "will become invalid due to sub-query pulling up" (prepjointree.cpp:1050);
- Hint是否真正吃到, 以EXPLAIN的unused hint警告为准, 见7.2。

---

### 7. Hint实战案例: SMP计划下的Hint生效语义与验证

前6节把Hint当作"告诉优化器用哪个连接/扫描方法"的单机手段。现场真正高频的三个问题是:
Hint写了不生效怎么定位 (7.1/7.2)、SMP计划里Hint怎么改流形态 (7.3)、并行度与Hint谁说了算 (7.4)。
原文第三部分 (Rewrite Rule) 被截断丢失, 其主干 — GUC位表、REWRITE约束Hint、双门验证方法 — 收在7.5补齐。

#### 7.1 Hint生效机制: hint_value优先于代价

**核心机制**: openGauss的Hint不改代价, 而是给路径打hint_value分, 路径比较时hint_value先于startup/total cost:

```cpp
// src/gausskernel/optimizer/util/pathnode.cpp
// set_hint_value (pathnode.cpp:1328): 每条新路径创建时调用, 逐类打分:
//   set_scan_hint (:1168) / set_join_hint (:1220) /
//   set_stream_hint (:1118) / set_predpush_same_level_hint (:1297)
//   命中正向Hint      → path->hint_value++
//   命中No类负向Hint  → path->hint_value--
//   (hint_value 字段: src/include/nodes/relation.h:1152)

// compare_path_costs_fuzzily (pathnode.cpp:468): add_path的路径淘汰入口
if (path1->hint_value > path2->hint_value)   // :471
    return COSTS_BETTER1;
else if (path1->hint_value < path2->hint_value)   // :473
    return COSTS_BETTER2;
// hint_value分出高下就直接定胜负, 代价根本不参与比较;
// cheapest路径挑选一路的 obtain_cheaper_path (:565, 先比hint_value :568-571) 同样先比hint_value
```

**三条推论**:

1. Hint是"钦点"不是"调价": 与 enable_nestloop=off 这类调代价开关本质不同, 命中Hint的路径哪怕代价更高也胜出;
2. 前提是路径客观存在: 索引不存在时 IndexScan Hint 不会无中生有, 只落进unused报告 (见7.2)。所以Hint修不了"缺索引/统计信息失真"这类根因;
3. SMP场景Hint的正确定位: 在并行计划内部钦点流形态与连接方法, 或用Rows Hint修正基数让并行计划在代价层胜出 — 而不是用Hint"打开"并行 (并行开关只有query_dop, 见7.4)。

#### 7.2 生效状态验证: unused hint警告链路

**警告链路**:

```cpp
// parse_hint.cpp:829  desc_hint_in_state  ← planner.cpp:2068 子查询规划收尾
// (subquery_planner, planner.cpp:1334 内) 调用
//   遍历 join/row/rewrite/gather/stream/scan/blockname/set/no_gpc/
//        predpush_same_level 十个Hint列表 (:835-844) + skew 列表 (:847-854)
//   find_unused_hint_to_buf (:811) 仅收 HINT_STATE_NOTUSED (:818),
//   拼成 "unused hint:%s" (:856) 挂到 glob->hint_warning
//   (glob->hint_warning 字段: src/include/nodes/relation.h:257)
// planner.cpp:1020  标准规划收尾 (standard_planner): 拷入 PlannedStmt.plan_hint_warning
//   (字段: src/include/nodes/plannodes.h:182)
// explain.cpp:1312  EXPLAIN收尾: output_hint_warning(..., WARNING) 逐条上抛
//   (output_hint_warning 定义: parse_hint.cpp:3795)
// postgres.cpp:1433 普通执行路径: 同一份警告以 DEBUG1 级输出 (默认看不见)
```

**验证配方**:

```sql
-- 写Hint必配EXPLAIN对答案: WARNING比计划形状更早告诉你Hint没吃到
EXPLAIN
SELECT /*+ IndexScan(orders) */ * FROM orders WHERE customer_id = 42;

-- 情形A: 计划走Index Scan且无WARNING → Hint生效 (HINT_STATE_USED)
-- 情形B: WARNING:  unused hint: IndexScan(orders)
--        → 路径不存在或被前置条件过滤: 索引缺失/表达式不匹配/SMP禁用清单命中
-- 情形C: WARNING:  SetHint is invalid. Parameter [xxx] is not in whitelist.
--        → SET Hint写了白名单外参数, 解析期即丢弃 (见7.4)

-- HintStatus四态 (parse_hint.h:117-122): NOTUSED / USED / DUPLICATION / ERROR
-- 重复Hint由 drop_duplicate_* 系列在转换阶段去重并标DUPLICATION
```

#### 7.3 SMP计划对照: Stream Hint与Rows Hint

SMP计划里多出来的Streaming节点就是SMP的"形态", 两类Hint直接作用其上:

- `/*+ Broadcast(t) */` / `/*+ Redistribute(t) */` → StreamHint (stream_type + negative,
  parse_hint.h StreamHint 结构), pathnode.cpp:1118 set_stream_hint 在新建StreamPath类型与
  Hint一致时 (bms_equal joinrelids 且 stream_type == streamPath->type) 置USED并加hint_value分;
- 计划里流类型标签 LOCAL REDISTRIBUTE / LOCAL BROADCAST / LOCAL ROUNDROBIN 来自
  stream_cost.cpp:24 parallel_stream_info_print 的distriType映射 (:46/:50/:54);
  (LOCAL GATHER与LOCAL ROUNDROBIN以consumerDop==1分界, execStream.cpp:157);
  EXPLAIN的Streaming节点把 `(type: ...)` 拆进options列 (explain.cpp:10396
  PlanTable::set_plan_table_streaming_ops);
- `/*+ Rows(t1 t2 #N) */` → relnode.cpp:579 adjust_rows_according_to_hint, 四种运算
  (#绝对值 / +加 / -减 / *乘, parse_hint.h:155-160 RowsValueType) 直接改rel->rows。

```sql
-- 对照实验: 同一查询三份计划
-- ① 串行基线
SET query_dop = 1;
EXPLAIN SELECT c.region_id, SUM(o.net_amount)
FROM orders o JOIN customers c ON o.customer_id = c.customer_id
GROUP BY c.region_id;
-- Hash Join → HashAggregate, 无Streaming节点

-- ② 开SMP (query_dop正负值语义/代价模型见09篇, 本文不重复)
SET query_dop = 4;
EXPLAIN SELECT c.region_id, SUM(o.net_amount)
FROM orders o JOIN customers c ON o.customer_id = c.customer_id
GROUP BY c.region_id;
-- 计划插入Streaming节点, 典型形态:
--  id | operation
--   1 | ->  Streaming (type: LOCAL GATHER)          ← 多路producer收拢到1路consumer
--   2 |     ->  HashAggregate
--   3 |         ->  Hash Join
--   4 |             ->  Streaming (type: LOCAL REDISTRIBUTE)  ← 按连接键重分布

-- ③ 钦点流形态 + 修基数
EXPLAIN SELECT /*+ Broadcast(customers) Rows(orders customers #5000000) */
       c.region_id, SUM(o.net_amount)
FROM orders o JOIN customers c ON o.customer_id = c.customer_id
GROUP BY c.region_id;
-- customers小表走广播, 避免orders大表被重分布;
-- Rows把该连接的估算行数钉成500万, 流代价随基数变化, 并行计划更容易胜出
```

**判读要点**:

- Streaming行出现即SMP已启用; 标签前缀LOCAL=同节点内线程间分发, 无LOCAL前缀=跨节点;
- Broadcast Hint通常配"小表广播、大表不动"; Redistribute反之;
- 基数失真是SMP计划"选错流形态"的第一大原因: Rows Hint是现场A/B的捷径, 根治靠ANALYZE;
- Skew Hint (文法 hint_gram.y:547 `Skew_P '(' skew_relist column_list_p value_list_p ')'`,
  另有不含值列表的两参形式 :563) 治流数据倾斜, 倾斜值单独走优化路径;
  transform 在 parse_hint.cpp:3329 transform_skew_hint (经 :3290 set_skew_hint 转成 SkewHintTransf);
  优化器侧倾斜代价在 src/gausskernel/optimizer/util/joinskewinfo.cpp, 执行侧细节本文不展开。

#### 7.4 与query_dop的交互决策表

**SET Hint与白名单**: Hint关键字枚举 (parse_hint.h:90-113 HintKeyword) 里没有DOP专用项, 单查询调DOP只能走SET Hint, 且SET Hint受白名单硬约束:

```sql
-- SET Hint语法: /*+ SET(param value) */, 只认白名单
-- (hint_gram.y:246 解析期调 check_set_hint_in_white_list, 二分查找 bsearch;
--  白名单数组 G_SET_HINT_WHITE_LIST parse_hint.cpp:3828, 查找函数 :3880)
-- 与SMP/改写直接相关的在册参数: query_dop (:3863) / rewrite_rule (:3865) / enable_stream_operator (:3856)
-- 其余在册: enable_seqscan/enable_indexscan/enable_hashjoin/... 路径开关类,
--           seq_page_cost/random_page_cost/cpu_tuple_cost/... 代价类

-- 单条查询开SMP, 会话其余语句不受影响:
SELECT /*+ SET(query_dop 4) */ c.region_id, SUM(o.net_amount)
FROM orders o JOIN customers c ON o.customer_id = c.customer_id
GROUP BY c.region_id;

-- 白名单外参数: WARNING: SetHint is invalid. Parameter [xxx] is not in whitelist.
-- 该Hint整体作废, 不进unused报告 — 解析期就已丢弃
```

**交互决策表**:

| 现场目标 | 用什么 | 依据/边界 |
|---------|--------|----------|
| 会话级固定并行度 | `SET query_dop = N` | 正值静态/负值动态语义见09篇 |
| 单条查询开/关SMP, 会话其余不动 | `/*+ SET(query_dop N) */` | 白名单放行; 无DOP专用Hint关键字 |
| 并行计划总输给串行 (基数失真) | `/*+ Rows(...) */` 修基数后A/B | 并行与否在代价层裁决, Hint只在路径形态层 |
| 并行计划流形态不对 (大表被重分布) | `/*+ Broadcast(小表) */` 等 | 钦点StreamPath, 见7.3 |
| Hint全到位仍是串行 | 查第一部分禁用清单 | 递归/游标表达式/COPY查询/外层已有流对象优先级高于任何Hint (事务块条目存疑, 见4.3) |
| 验证某改写是否参与计划 | `/*+ REWRITE(rule) */` 反证 | 点名即禁用, 对照计划diff, 见7.5 |

#### 7.5 改写规则 (Rewrite Rule) 的验证方法

**GUC位表**: rewrite_rule 是PGC_USERSET + GUC_LIST_INPUT的整型位标志GUC
(guc_sql.cpp:3090注册, 默认值 MAGIC_SET (:3098), 逗号名单经 rewrite_options[] (:243) 映射到位;
位定义 src/include/utils/guc.h:400-412 rewrite_param, 位门宏 guc.h:452 ENABLE_PRED_PUSH):

| 规则名 | 位标志 | 作用 (源码注释口径) |
|--------|--------|--------------------|
| lazyagg | LAZY_AGG | allow lazy agg (惰性聚合) |
| magicset | MAGIC_SET | allow query qual push (子查询qual注入) |
| partialpush | PARTIAL_PUSH | allow partial push (部分下推) |
| uniquecheck | SUBLINK_PULLUP_WITH_UNIQUE_CHECK | 子链接上提+唯一性校验 |
| disablerep | SUBLINK_PULLUP_DISABLE_REPLICATED | 禁止上提到复制表 |
| intargetlist | SUBLINK_PULLUP_IN_TARGETLIST | 目标列子链接上提 |
| predpush | PRED_PUSH | 谓词推入子查询块 |
| predpushnormal / predpushforce | PRED_PUSH_NORMAL / FORCE | 谓词推入的普通档/强制档 |
| disable_pullup_expr_sublink | SUBLINK_PULLUP_DISABLE_EXPR | 禁止表达式子链接上提 |
| enable_sublink_pullup_enhanced | SUBLINK_PULLUP_ENHANCED | 增强子链接上提 |
| remove_redundant_distinct_group_by | REMOVE_REDUNDANT_DISTINCT_GROUP_BY | 去冗余DISTINCT/GROUP BY |

注意: **源码默认值 = MAGIC_SET, 即默认只有magicset位开** — lazyagg/predpush等默认全关。
与多数现场预期相反, 动手前先 `SHOW rewrite_rule;` 看底。

**双门条件**: 每个改写点都长成同一个样子, GUC位与REWRITE约束Hint缺一不可:

```cpp
// GUC位 && REWRITE约束Hint 双门 (planner.cpp:1495 / subselect.cpp:4384,5663 / prepjointree.cpp:235,719)
if ((LAZY_AGG & u_sess->attr.attr_sql.rewrite_rule) && permit_from_rewrite_hint(root, LAZY_AGG)) {
    // 真正做lazyagg改写
}
// permit_from_rewrite_hint (parse_hint.cpp:3540): /*+ REWRITE(...) */ 点名的规则 → return false
// 即 REWRITE Hint 是"点名即禁用"的约束语义, 不是"点名即启用"!
```

REWRITE Hint支持的规则名 (get_rewrite_rule_bits parse_hint.cpp:3487, 名单外报WARNING :3509):
lazyagg, magicset, partialpush, uniquecheck, disablerep, intargetlist,
disable_pullup_expr_sublink, enable_sublink_pullup_enhanced。
predpush不在此名单 — 它有独立的PREDPUSH Hint:
`/*+ predpush(表1 表2) */` 定向推入, `/*+ No Predpush */` 整体禁用
(permit_predpush parse_hint.cpp:3811 只看首个predpush hint的negative位, 所以No类必须写在前);
文法还接受 `No_P rewrite_hint` 负向形式 (hint_gram.y:150), 但产生式原样返回 `$2` 不置任何
negative 标志, 且 RewriteHint 结构无 negative 字段 (parse_hint.h:258-262) —
即该写法在语法上通过、语义上与正向写法完全相同, 无负向效果。

**验证配方**:

```sql
-- 三份计划diff法: 改写是否参与, 一眼可辨
-- ① 默认底座
SHOW rewrite_rule;                  -- 默认仅magicset位
EXPLAIN SELECT ...;                 -- 记下计划形状

-- ② 会话开目标规则
SET rewrite_rule = 'lazyagg';       -- 只留lazyagg位
EXPLAIN SELECT ...;                 -- 聚合节点位置变化 = lazyagg参与

-- ③ 单查询反证 (REWRITE约束Hint)
EXPLAIN SELECT /*+ REWRITE(lazyagg) */ ...;
-- 点名即禁用 → 若计划退回①的形状, 证明②的差异确由该规则引起

-- predpush同理: /*+ predpush(子查询侧 外层侧) */ 钦点推入位置;
--               整体禁用用 No Predpush (REWRITE名单不含predpush)
```

---

## 总结

- SMP启用是"禁用条件清单+代价"双闸, Hint不是第三闸: 递归CTE/游标表达式/COPY查询等条件优先级高于任何Hint, 命中即降串行, Hint救不回。
- Hint的生效机制是hint_value而非代价: pathnode.cpp set_hint_value给路径打分, compare_path_costs_fuzzily与obtain_cheaper_path先比hint_value再比代价 — 命中Hint的路径无条件胜出, 与enable_xxx=off调代价法本质不同。
- 写Hint必配EXPLAIN对答案: 未生效Hint以"unused hint:"WARNING上抛 (explain.cpp:1312 output_hint_warning), 普通执行时仅DEBUG1级 (postgres.cpp:1433); HintStatus四态 NOTUSED/USED/DUPLICATION/ERROR, 重复Hint由drop_duplicate_*去重。
- SMP计划里Hint改的是流形态: Broadcast/Redistribute作用于StreamPath (set_stream_hint), 计划标签LOCAL REDISTRIBUTE/LOCAL BROADCAST/LOCAL ROUNDROBIN (stream_cost.cpp映射); Rows Hint四种运算(#/+/−/*)直接改rel->rows (adjust_rows_according_to_hint), 是并行计划A/B的基数修正捷径。
- 并行度没有专用Hint关键字: HintKeyword枚举无DOP项, 单查询调DOP只能走 `/*+ SET(query_dop N) */`, 且SET Hint受G_SET_HINT_WHITE_LIST白名单硬约束 (query_dop/rewrite_rule/enable_stream_operator在册), 白名单外参数解析期即WARNING作废。
- 改写规则是"GUC位 && REWRITE约束Hint"双门: rewrite_rule源码默认仅MAGIC_SET位 (lazyagg/predpush默认关); `/*+ REWRITE(rule) */` 是点名即禁用的约束语义 (permit_from_rewrite_hint命中返回false), 与直觉相反; predpush不进REWRITE名单, 由独立PREDPUSH Hint控制。
- Hint修不了根因: 缺路径(缺索引)、基数失真(统计信息陈旧)、SMP禁用条件, 这三类问题的正解分别是建索引、ANALYZE、改写语句/会话参数; Hint定位是验证与临时纠偏。

## 版本注记

- 已逐项源码对账（2026-11-30，基线 openGauss-server-v6.0.0 本机树）：核 48 条源码级断言，修正 21 处，未决 3 项（见下）。全文行级锚已按树内真实行号补齐，原 ⚓待锚 三处全部定锚。
- 修正清单：① ParallelDesc 定义位置为 src/include/optimizer/stream_cost.h:53（非 streampath.cpp），字段为 consumerDop/producerDop/distriType，类型 SmpStreamType；② StreamType 实为 STREAM_GATHER 等 7 值枚举，LOCAL_*/REMOTE_* 值属 SmpStreamType；③ 无 OptimizerContext 结构体，实体为 knl_u_optimizer_context（knl_session.h:322）；④ enable_smp GUC 不存在（含 u_sess->attr.attr_sql.enable_smp 引用）；⑤ query_dop 默认 1、范围单机 1..64/集群 -64..64；⑥ smp_thread_count/max_smp_thread_count/smp_thread_cost 非 GUC；⑦ min_parallel_table_scan_size/min_parallel_index_scan_size/max_parallel_workers_per_gather 不存在；⑧ check_smp_available 函数不存在，实际门控为 set_default_stream（streamplan_single.cpp:76）；⑨ 事务块禁用 SMP 无源码门控（存疑保留）；⑩ copy.cpp 仅覆盖 COPY 查询规划；⑪ 递归查询动作是临时压 query_dop=1（prepunion.cpp:151）非关 smp_enabled；⑫ max_stream_num/max_join_num/内存伪代码/get_available_smp_workers 均无源码对应（前三者存疑或删，后者改为 dynsmp 链路）；⑬ HintStatus 为四态（含 HINT_STATE_ERROR）；⑭ HintKeyword 枚举补末尾两项 CHOOSE_ADAPTIVE_GPLAN/NO_GPC；⑮ BlockName 语法定锚 hint_gram.y:110（BlockName(块名)，子查询上提即作废并告警）；⑯ Skew 定锚 hint_gram.y:547 + parse_hint.cpp:3329 transform_skew_hint；⑰ No_P rewrite_hint 定论：文法接受但 RewriteHint 无 negative 字段，无负向语义。
- 未决 3 项（树内无法定位，正文已按存疑标注）：事务块中禁用 SMP 的门控、Stream 节点数量阈值（原文 max_stream_num）、内存不足门控（原文 estimated_memory_per_thread 伪代码）。
- 2026-11-05 断尾补齐, 原文500行截断。原文断于6.1节JOIN方法Hint示例1的SQL代码块内 (HashJoin示例未闭合): 本次补完该示例与示例2 (No前缀负向Hint) 及匹配规则要点, 并顺势补写第7节"SMP计划下的Hint生效语义与验证" — 生效机制 (7.1 hint_value)、状态验证 (7.2 unused警告链路)、SMP计划对照 (7.3 Stream/Rows Hint)、query_dop交互决策表 (7.4 SET Hint白名单)、改写规则验证方法 (7.5 GUC位表+REWRITE约束Hint+双门)。
- 原文目录承诺的8~10节 (Rewrite Rule概述/配置/实战案例) 在截断处丢失, 未单独重建; 其主干已并入7.5, 目录第三部分已改为注明。

## 来源

- 源码基线: openGauss-server-v6.0.0 — src/common/backend/parser/parse_hint.cpp (desc_hint_in_state/find_unused_hint_to_buf/output_hint_warning/permit_from_rewrite_hint/get_rewrite_rule_bits/permit_predpush/G_SET_HINT_WHITE_LIST/check_set_hint_in_white_list)、src/common/backend/parser/hint_gram.y (No_P前缀文法/rewrite_hint/set_hint白名单拦截/skew_hint)、src/include/parser/parse_hint.h (HintKeyword枚举/HintStatus四态/JoinMethodHint/RowsHint/StreamHint/SkewHint/RewriteHint/SetHint)、src/gausskernel/optimizer/util/pathnode.cpp (set_hint_value/set_scan_hint/set_join_hint/set_stream_hint/compare_path_costs_fuzzily/obtain_cheaper_path/find_hinted_path)、src/gausskernel/optimizer/util/relnode.cpp (adjust_rows_according_to_hint)、src/gausskernel/optimizer/path/joinpath.cpp (find_specific_join_hint)、src/gausskernel/optimizer/plan/planner.cpp (desc_hint_in_state调用点/plan_hint_warning传递/LAZY_AGG与PARTIAL_PUSH改写门)、src/gausskernel/optimizer/plan/subselect.cpp 与 prep/prepjointree.cpp (改写点双门)、src/gausskernel/optimizer/commands/explain.cpp (output_hint_warning/PlanTable::set_plan_table_streaming_ops)、src/gausskernel/process/tcop/postgres.cpp (DEBUG1输出plan_hint_warning)、src/gausskernel/process/stream/stream_cost.cpp 与 execStream.cpp (distriType→标签映射)、src/include/optimizer/stream_cost.h (StreamType)、src/include/utils/guc.h (rewrite_param位标志/ENABLE_PRED_PUSH宏)、src/common/backend/utils/misc/guc/guc_sql.cpp (rewrite_options[]/rewrite_rule注册默认MAGIC_SET)
- 原文 2026-04 学习档案 (优化器系列第十部分, 500行截断版)
- 关联: VastBase_Optimizer_09_Parallel_Executor_Tuning_Deep_Dive.md (query_dop语义/SMP代价模型/流执行机制, 本文Hint侧不重复)
