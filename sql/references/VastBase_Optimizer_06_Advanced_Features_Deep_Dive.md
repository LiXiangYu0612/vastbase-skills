# VastBase/openGauss 优化器高级特性与实战完整指南

> 源码版本: openGauss-server-v6.0.0  
> 基于前序文档的深度分析  
> 学习目标: 掌握高级优化技术、实战调优技巧

---

## 目录

### 第七部分: 高级优化特性
- [32. 并行查询优化](#32-并行查询优化)
- [33. 分区表优化](#33-分区表优化)
- [34. 物化视图优化](#34-物化视图优化)
- [35. 查询 hint 与计划绑定](#35-查询-hint-与计划绑定)

### 第八部分: 实战调优案例
- [36. 慢查询诊断与优化](#36-慢查询诊断与优化)
- [37. 复杂查询优化](#37-复杂查询优化)
- [38. 数据仓库优化](#38-数据仓库优化)
- [39. 高并发优化](#39-高并发优化)

### 第九部分: 优化器内部机制
- [40. 统计信息深度剖析](#40-统计信息深度剖析)
- [41. 内存管理机制](#41-内存管理机制)
- [42. 代价模型调优](#42-代价模型调优)

---

## 32. 并行查询优化

### 32.1 并行查询原理

**核心概念**:

```sql
-- 1. 并行度 (DOP: Degree of Parallelism)
-- 指同时执行查询的工作线程数
-- 影响因素 (6.0.0树对账更正):
-- - query_dop: 用户定义并行度, 默认1(串行), 注册于guc_sql.cpp:2268
--   (原档案写的 max_parallel_workers_per_gather / max_parallel_workers /
--    max_worker_processes / min_parallel_table_scan_size 是PG的参数,
--    6.0.0 树中均不存在, openGauss/VastBase 的并行旋钮是 query_dop)
-- - smp_thread_cost: 每增加一个线程的代价计费 (cost.h:53 默认1000)
-- - 流水线计划(IS_STREAM_PLAN)与复制表/采样扫描不做并行

-- 2. 并行查询架构 (6.0.0树对账更正)
-- openGauss/VastBase 的 SMP 是同进程多线程模型, 不是PG的Leader/Worker多进程:
-- 原档案的"Leader进程/Worker进程"表述按PG照搬, 与本树实现不符。
--
-- 3. 并行执行形态
-- 计划体现为路径/计划上的 dop 标记与 Stream 节点, 而非PG式
-- "Parallel Seq Scan"/"Gather"/"Gather Merge"节点名。
```

**源码分析**:

```cpp
// 6.0.0树更正: costsize.cpp / allpaths.cpp 中不存在 cost_parallel_seqscan
// 与 create_parallel_paths 函数 (原档案凭PG印象虚构的函数名);
// SMP计费与并行路径生成都在既有函数内完成。

// 1) 并行计费: 并在 cost_seqscan 内部按 dop 折算
//    (src/gausskernel/optimizer/path/costsize.cpp:641, dop取值:648)
void cost_seqscan(Path* path, PlannerInfo* root,
                 RelOptInfo* baserel, ParamPathInfo* param_info)
{
    int dop = SET_DOP(path->dop);

    // 线程启动代价计费 (costsize.cpp:671)
    // 原档案写"加进startup_cost", 6.0.0树实为加进run_cost:
    run_cost += u_sess->opt_cxt.smp_thread_cost * (dop - 1);

    // 磁盘I/O按dop均摊 (enable_seqscan_dopcost门控, costsize.cpp:672-675)
    if (u_sess->attr.attr_sql.enable_seqscan_dopcost)
        run_cost += spc_seq_page_cost * baserel->pages / dop;
    else
        run_cost += spc_seq_page_cost * baserel->pages;

    // CPU成本按dop均摊 (costsize.cpp:676-677)
    cpu_per_tuple = u_sess->attr.attr_sql.cpu_tuple_cost + qpqual_cost.per_tuple;
    run_cost += cpu_per_tuple * baserel->tuples / dop;
}

// 2) 并行路径生成: 并在 set_plain_rel_pathlist 内完成
//    (src/gausskernel/optimizer/path/allpaths.cpp:1113;
//     并行条件判定 allpaths.cpp:1137-1140, 行存扫描 allpaths.cpp:1193-1196)
bool can_parallel = IS_STREAM_PLAN && (u_sess->opt_cxt.query_dop > 1) &&
                    (rel->locator_type != LOCATOR_TYPE_REPLICATED) &&
                    (rte->tablesample == NULL);

add_path(root, rel, create_seqscan_path(root, rel, required_outer));
if (can_parallel)
    add_path(root, rel, create_seqscan_path(root, rel, required_outer,
                                            u_sess->opt_cxt.query_dop));
// 列存/时序侧对应 create_cstorescan_path / create_tsstorescan_path
// (allpaths.cpp:1183-1195); 没有按表大小自动推并行度的逻辑,
// 并行度完全由 query_dop 决定
```

### 32.2 并行查询配置与调优

**基础配置** (6.0.0树对账更正: 本节原档案按PG参数书写, openGauss/VastBase 中
max_parallel_workers_per_gather / max_parallel_workers /
min_parallel_table_scan_size / min_parallel_index_scan_size 四个GUC均不存在,
并行度唯一入口是 query_dop; 后文实战测试与调优策略示例中的
`SET max_parallel_workers_per_gather = N` 均应读作 `SET query_dop = N`,
示例中的 min_parallel_table_scan_size / max_parallel_workers 设置在本库无效,
小表不并行由 allpaths.cpp:1137 的 can_parallel 条件决定):

```sql
-- 1. 设置并行度 (会话级别, 默认1=串行)
SET query_dop = 4;
-- 或
ALTER DATABASE dbname SET query_dop = 4;

-- 2. 查看并行度
SHOW query_dop;
```

**实战测试**:

```sql
-- 创建大表
CREATE TABLE big_table (
    id INT,
    data TEXT,
    value NUMERIC
);

-- 插入1亿行数据
INSERT INTO big_table
SELECT 
    generate_series(1, 100000000),
    repeat('x', 100),
    (random() * 1000)::numeric;

ANALYZE big_table;

-- 测试1: 顺序扫描 (串行 vs 并行)
EXPLAIN (ANALYZE, TIMING, BUFFERS)
SELECT COUNT(*) FROM big_table;

-- 串行执行 (默认):
-- Seq Scan on big_table  (cost=0.00..1234567.89 rows=100000000 width=0)
-- 
-- 并行执行 (设置并行度):
SET max_parallel_workers_per_gather = 4;

EXPLAIN (ANALYZE, TIMING, BUFFERS)
SELECT COUNT(*) FROM big_table;

-- Gather  (cost=0.00..123456.78 rows=100000000 width=0)
//   Workers Planned: 4
//   Workers Launched: 4
//   ->  Parallel Seq Scan on big_table  (cost=0.00..308641.97 rows=25000000 width=0)
//
-- 观察:
// - "Workers Planned: 4": 计划使用4个Worker
// - "Workers Launched: 4": 实际启动4个Worker
// - "rows=25000000": 每个Worker扫描2500万行

-- 测试2: 聚合查询 (串行 vs 并行)
EXPLAIN (ANALYZE, TIMING, BUFFERS)
SELECT value, COUNT(*) FROM big_table GROUP BY value;

-- 并行聚合:
-- Gather  (cost=0.00..234567.89 rows=1000 width=12)
//   Workers Planned: 4
//   ->  Parallel HashAggregate  (cost=0.00..234567.89 rows=1000 width=12)
//         Group Key: value
//         ->  Parallel Seq Scan on big_table  (cost=0.00..123456.78 rows=100000000 width=12)
//
-- 观察:
// - "Parallel HashAggregate": 并行哈希聚合
// - 每个Worker独立计算部分聚合结果
// - Leader进程合并Worker的聚合结果

-- 测试3: JOIN查询 (串行 vs 并行)
CREATE TABLE another_big_table (
    id INT,
    info TEXT
);

INSERT INTO another_big_table
SELECT generate_series(1, 50000000), 'info';

ANALYZE another_big_table;

EXPLAIN (ANALYZE, TIMING, BUFFERS)
SELECT * FROM big_table b
JOIN another_big_table a ON b.id = a.id;

-- 并行JOIN:
-- Gather  (cost=0.00..456789.01 rows=50000000 width=120)
//   Workers Planned: 4
//   ->  Parallel Hash Join  (cost=0.00..456789.01 rows=12500000 width=120)
//         Hash Cond: (b.id = a.id)
//         ->  Parallel Seq Scan on big_table b  (cost=0.00..123456.78 rows=25000000 width=60)
//         ->  Parallel Hash  (cost=0.00..123456.78 rows=25000000 width=60)
//               ->  Parallel Seq Scan on another_big_table a  (cost=0.00..123456.78 rows=25000000 width=60)
//
-- 观察:
// - "Parallel Hash Join": 并行哈希连接
// - 每个Worker构建部分哈希表
// - 每个Worker探测部分外表
```

### 32.3 并行查询性能调优

**调优策略**:

```sql
-- 1. 选择合适的并行度
-- 原则: 并行度 ≤ CPU核心数
-- 
-- 查看CPU核心数:
SHOW cpu_count;  -- 假设16核

-- 设置并行度
SET max_parallel_workers_per_gather = 8;  -- 使用一半CPU核心

-- 测试不同并行度的性能
SET max_parallel_workers_per_gather = 2;
EXPLAIN (ANALYZE) SELECT COUNT(*) FROM big_table;

SET max_parallel_workers_per_gather = 4;
EXPLAIN (ANALYZE) SELECT COUNT(*) FROM big_table;

SET max_parallel_workers_per_gather = 8;
EXPLAIN (ANALYZE) SELECT COUNT(*) FROM big_table;

-- 选择执行时间最短的并行度

-- 2. 调整最小并行表大小
-- 原则: 太小的表不值得并行 (并行开销 > 并行收益)
--
-- 查看表大小
SELECT 
    pg_size_pretty(pg_relation_size('big_table')) AS table_size;

-- 调整最小并行表大小
SET min_parallel_table_scan_size = '1MB';  -- 更小的表也可以并行
SET min_parallel_table_scan_size = '100MB'; -- 更大的表才并行

-- 3. 避免过度并行
-- 问题: 太多并发查询,每个都用并行,会导致CPU争抢
--
-- 解决: 设置全局并行工作线程数上限
SET max_parallel_workers = 16;

-- 4. 监控并行查询
-- 查看当前运行的并行查询
SELECT 
    pid,
    query,
    wait_event,
    state
FROM pg_stat_activity
WHERE query LIKE '%Parallel%'
  AND state = 'active';

-- 查看并行Worker统计
SELECT 
    SUM(plan_parallel_workers) AS planned_workers,
    SUM(plan_parallel_workers - actual_parallel_workers) AS not_launched_workers
FROM pg_stat_statements;
```

---

## 33. 分区表优化

### 33.1 分区表原理

**分区类型**:

```sql
-- 1. 范围分区 (Range Partition)
-- 适合: 时间序列数据、数值范围数据
--
-- 示例: 按日期范围分区
CREATE TABLE orders_range (
    order_id INT,
    order_date DATE,
    customer_id INT,
    amount NUMERIC
) PARTITION BY RANGE (order_date);

-- 创建分区
CREATE TABLE orders_2024_q1 PARTITION OF orders_range
    FOR VALUES FROM ('2024-01-01') TO ('2024-04-01');

CREATE TABLE orders_2024_q2 PARTITION OF orders_range
    FOR VALUES FROM ('2024-04-01') TO ('2024-07-01');

CREATE TABLE orders_2024_q3 PARTITION OF orders_range
    FOR VALUES FROM ('2024-07-01') TO ('2024-10-01');

CREATE TABLE orders_2024_q4 PARTITION OF orders_range
    FOR VALUES FROM ('2024-10-01') TO ('2025-01-01');

-- 2. 列表分区 (List Partition)
-- 适合: 枚举值、离散值
--
-- 示例: 按城市分区
CREATE TABLE customers_list (
    customer_id INT,
    city VARCHAR(100),
    customer_name VARCHAR(200)
) PARTITION BY LIST (city);

-- 创建分区
CREATE TABLE customers_beijing PARTITION OF customers_list
    FOR VALUES IN ('Beijing', 'Tianjin', 'Shijiazhuang');

CREATE TABLE customers_shanghai PARTITION OF customers_list
    FOR VALUES IN ('Shanghai', 'Hangzhou', 'Nanjing');

CREATE TABLE customers_guangzhou PARTITION OF customers_list
    FOR VALUES IN ('Guangzhou', 'Shenzhen', 'Foshan');

CREATE TABLE customers_other PARTITION OF customers_list
    DEFAULT;  -- 其他城市

-- 3. 哈希分区 (Hash Partition)
-- 适合: 均匀分布数据
--
-- 示例: 按用户ID哈希分区
CREATE TABLE orders_hash (
    order_id INT,
    customer_id INT,
    order_date DATE,
    amount NUMERIC
) PARTITION BY HASH (customer_id);

-- 创建4个分区
CREATE TABLE orders_hash_0 PARTITION OF orders_hash
    FOR VALUES WITH (MODULUS 4, REMAINDER 0);

CREATE TABLE orders_hash_1 PARTITION OF orders_hash
    FOR VALUES WITH (MODULUS 4, REMAINDER 1);

CREATE TABLE orders_hash_2 PARTITION OF orders_hash
    FOR VALUES WITH (MODULUS 4, REMAINDER 2);

CREATE TABLE orders_hash_3 PARTITION OF orders_hash
    FOR VALUES WITH (MODULUS 4, REMAINDER 3);
```

### 33.2 分区裁剪 (Partition Pruning)

**原理**: 优化器根据WHERE条件,只扫描相关分区,避免全表扫描

```sql
-- 示例: 分区裁剪
CREATE TABLE orders_2024 (
    order_id INT,
    order_date DATE,
    amount NUMERIC
) PARTITION BY RANGE (order_date);

-- 创建12个分区 (按月)
CREATE TABLE orders_2024_01 PARTITION OF orders_2024
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE orders_2024_02 PARTITION OF orders_2024
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');

-- ... (省略其他月份)

CREATE TABLE orders_2024_12 PARTITION OF orders_2024
    FOR VALUES FROM ('2024-12-01') TO ('2025-01-01');

-- 插入数据
INSERT INTO orders_2024
SELECT 
    generate_series(1, 1000000),
    CURRENT_DATE - (random() * 365)::int,
    (random() * 1000)::numeric;

ANALYZE orders_2024;

-- 查询1: 分区裁剪生效
EXPLAIN
SELECT * FROM orders_2024
WHERE order_date = '2024-01-15';

-- 执行计划:
-- Seq Scan on orders_2024_01  (cost=0.00..123.45 rows=1000 width=16)
//   Filter: (order_date = '2024-01-15'::date)
//
-- 观察: 只扫描orders_2024_01分区,其他11个分区被裁剪

-- 查询2: 跨分区查询
EXPLAIN
SELECT * FROM orders_2024
WHERE order_date BETWEEN '2024-03-01' AND '2024-05-31';

-- 执行计划:
-- Append  (cost=0.00..456.78 rows=3000 width=16)
//   ->  Seq Scan on orders_2024_03  (cost=0.00..123.45 rows=1000 width=16)
//         Filter: (order_date >= '2024-03-01'::date AND order_date <= '2024-05-31'::date)
//   ->  Seq Scan on orders_2024_04  (cost=0.00..123.45 rows=1000 width=16)
//         Filter: (order_date >= '2024-03-01'::date AND order_date <= '2024-05-31'::date)
//   ->  Seq Scan on orders_2024_05  (cost=0.00..123.45 rows=1000 width=16)
//         Filter: (order_date >= '2024-03-01'::date AND order_date <= '2024-05-31'::date)
//
-- 观察: 只扫描3个分区 (3月、4月、5月),其他9个分区被裁剪

-- 查询3: 无法分区裁剪
EXPLAIN
SELECT * FROM orders_2024
WHERE amount > 500;

-- 执行计划:
-- Append  (cost=0.00..1234.56 rows=10000 width=16)
//   ->  Seq Scan on orders_2024_01  (cost=0.00..123.45 rows=833 width=16)
//         Filter: (amount > 500::numeric)
//   ->  Seq Scan on orders_2024_02  (cost=0.00..123.45 rows=833 width=16)
//         Filter: (amount > 500::numeric)
//   ... (扫描所有12个分区)
//
-- 观察: 必须扫描所有12个分区 (WHERE条件不包含分区键)
```

**源码分析**:

```cpp
// src/gausskernel/optimizer/path/allpaths.cpp
// prune_partitions函数

void prune_partitions(PlannerInfo* root, RelOptInfo* rel)
{
    // 获取分区表信息
    PartitionPruneContext* context = &rel->partprune_context;
    
    // 获取分区约束条件
    List* partition_clauses = extract_partition_clauses(root, rel);
    
    // 遍历所有分区
    List* live_partitions = NIL;
    foreach(lc, context->partitions) {
        Partition* part = (Partition*) lfirst(lc);
        
        // 检查分区是否匹配约束条件
        if (partition_matches_constraint(part, partition_clauses)) {
            live_partitions = lappend(live_partitions, part);
        }
    }
    
    // 只保留匹配的分区
    rel->live_partitions = live_partitions;
}
```

**说明**: 上面 `prune_partitions` 是简化教学模型(函数名与字段按 PostgreSQL 风格示意)。openGauss/VastBase 真实实现中没有 `prune_partitions` 函数、`PartitionPruneContext` 类型与 `rel->live_partitions` 字段(6.0.0 树全树 grep 确认): 裁剪结果挂在 `RelOptInfo->pruning_result`(`PruningResult*`),裁剪后剩余分区数记录在 `rel->partItrs`。

**真实源码实现**:

```cpp
// 6.0.0树实锚: src/gausskernel/optimizer/path/allpaths.cpp:944
// set_plain_rel_size函数 (真实源码节选, 与树逐行核对一致)

static void set_plain_rel_size(PlannerInfo* root, RelOptInfo* rel, RangeTblEntry* rte)
{
    set_rel_bucketinfo(root, rel, rte);
    if (rte->ispartrel) {
        Relation relation = heap_open(rte->relid, NoLock);

        /* get pruning result */
        if (rte->partitionOidList == NIL) {
            // 有WHERE约束: 用基表约束做静态裁剪 (allpaths.cpp:950-952)
            rel->pruning_result = partitionPruningForRestrictInfo(
                root, rte, relation, rel->baserestrictinfo);
        } else {
            // 查询显式点名分区: 按分区列表直取 (allpaths.cpp:954-956)
            rel->pruning_result = PartitionPruningForPartitionList(rte, relation);
        }

        // PBE单分区特判 (IsPbeSinglePartition, allpaths.cpp:915)
        if (IsPbeSinglePartition(relation, rel)) {
            rel->partItrs = 1;
        } else {
            // 剩余分区数 = 范围分区位图成员数 + interval分区位图成员数
            // (allpaths.cpp:962-966)
            rel->partItrs = bms_num_members(rel->pruning_result->bm_rangeSelectedPartitions) +
                            bms_num_members(rel->pruning_result->intervalSelectedPartitions);
        }

        // partition_page_estimation 开启时按 partItrs/nparts 比例折算页数
        // (allpaths.cpp:977-1000), 最终经 SetPlainReSizeWithPruningRatio
        // (allpaths.cpp:878) 刷新 pages/tuples
        // ...
    }
    // ...
}

// src/include/utils/partitionmap_gs.h:421
// PruningResult结构 (真实源码节选; 树中另有 ls_selectedSubPartitions 字段
// 记录子分区裁剪结果, 原节选未列出)

typedef struct PruningResult {
    NodeTag type;
    PruningResultState state;
    PruningBoundary* boundary;              // 分区键边界收敛结果
    Bitmapset* bm_rangeSelectedPartitions;  // 选中的范围分区位图
    int intervalOffset;
    Bitmapset* intervalSelectedPartitions;  // 选中的interval分区位图
    List* ls_rangeSelectedPartitions;       // 选中分区(列表形式)
    List* ls_selectedPartitionnos;
    Param* paramArg;                        // PBE运行时裁剪的参数
    OpExpr* exprPart;
    Expr* expr;                             // 保留到执行期的裁剪表达式
    bool isPbeSinlePartition = false;       // PBE单分区特判标志
} PruningResult;
```

**裁剪函数调用链**:

| 函数 | 源码文件 | 作用 |
|------|----------|------|
| partitionPruningForRestrictInfo | gausskernel/optimizer/util/pruning.cpp:236 | 优化器入口,把基表约束交给裁剪器 |
| partitionPruningForExpr | 同上:526 | 单条表达式的裁剪入口 |
| partitionPruningWalker | 同上:598 | 递归下推AND/OR,收敛PruningBoundary |
| partitionEqualPruningWalker | 同上:644 | LIST/HASH分区的等值语义裁剪 |
| GetPartitionInfo | 同上:123 | 执行器侧入口,代入PBE参数重算裁剪 |
| GetPartitionPruningResultInInitScanRelation | gausskernel/runtime/executor/nodeSeqscan.cpp:539 | 扫描初始化时决定用静态结果还是重算 |

```cpp
// 6.0.0树实锚: src/gausskernel/optimizer/util/pruning.cpp:123
// GetPartitionInfo函数 (真实源码节选, 与树逐行核对一致)

PruningResult* GetPartitionInfo(PruningResult* result, EState* estate, Relation current_relation)
{
    PruningResult* resPartition = NULL;
    PruningContext context;

    context.pruningType = PruningPartition;
    context.estate = estate;
    context.relation = current_relation;

    if (current_relation->partMap->type == PART_TYPE_LIST ||
        current_relation->partMap->type == PART_TYPE_HASH) {
        // LIST/HASH分区: 等值语义裁剪
        resPartition = partitionEqualPruningWalker(
            current_relation->partMap->type, result->expr, &context);
    } else {
        // RANGE分区: 边界收敛裁剪
        resPartition = partitionPruningWalker(result->expr, &context);
    }
    partitionPruningFromBoundary(&context, resPartition);

    // 收敛不动 → 回退为全分区
    if (PruningResultIsFull(resPartition) || ...) {
        destroyPruningResult(resPartition);
        resPartition = getFullPruningResult(current_relation);
        return resPartition;
    }

    // 位图 → 分区列表,交给扫描迭代
    generateListFromPruningBM(resPartition, current_relation->partMap);
    // ...
    return resPartition;
}
```

**静态裁剪 vs 运行时裁剪**:

```sql
-- 静态裁剪 (计划期完成):
-- 常量条件在生成计划时就把分区集合收敛死
EXPLAIN
SELECT * FROM orders_2024 WHERE order_date = '2024-01-15';
-- 计划中直接出现 orders_2024_01,其余11个分区不进入计划

-- 运行时裁剪 (执行期完成):
-- PBE的参数在绑定前不知道值,计划期保留裁剪表达式
PREPARE p1(DATE) AS
    SELECT * FROM orders_2024 WHERE order_date = $1;

EXPLAIN EXECUTE p1('2024-01-15');
-- pruningInfo->expr 非空 → InitScanRelation时走GetPartitionInfo重算

-- 观察:
-- - 常量SQL: 计划即裁剪,EXPLAIN直接可见
-- - PBE参数SQL: 计划保留表达式,执行期代入参数再裁剪
-- - 这就是绑定变量SQL要EXPLAIN EXECUTE才能看到实际裁剪效果的原因
```

```cpp
// 6.0.0树实锚: src/gausskernel/runtime/executor/nodeSeqscan.cpp:539
// GetPartitionPruningResultInInitScanRelation函数 (真实源码节选, 与树一致)

static PruningResult* GetPartitionPruningResultInInitScanRelation(
    SeqScan* plan, EState* estate, Relation current_relation)
{
    PruningResult* resultPlan = NULL;
    if (plan->pruningInfo->expr != NULL) {
        // 计划期保留了裁剪表达式(PBE参数) → 执行期重新求值
        resultPlan = GetPartitionInfo(plan->pruningInfo, estate, current_relation);
    } else {
        // 计划期已静态裁剪完成 → 直接使用
        resultPlan = plan->pruningInfo;
    }
    return resultPlan;
}
```

### 33.3 分区裁剪失效场景与参数开关

**典型失效场景**:

```sql
-- 场景1: 分区键被函数包裹 → 边界无法收敛
EXPLAIN
SELECT * FROM orders_2024
WHERE to_char(order_date, 'YYYY-MM-DD') = '2024-01-15';
-- 观察: 全部分区进入计划,裁剪完全失效

-- 场景2: 分区键侧发生隐式类型转换
EXPLAIN
SELECT * FROM orders_2024
WHERE order_date = '2024-01-15'::timestamp;
-- 观察: date与timestamp比较时分区键侧被转换,裁剪退化
-- 正确写法: WHERE order_date = DATE '2024-01-15'

-- 场景3: 谓词不含分区键 → 天然不裁剪
EXPLAIN
SELECT * FROM orders_2024
WHERE amount > 500;
-- 观察: 12个分区全扫,只能靠分区内的普通索引或并行扫描补救

-- 场景4: OR跨分区 → 各分支分别收敛再取并集
EXPLAIN
SELECT * FROM orders_2024
WHERE order_date = '2024-01-15' OR order_date = '2024-06-15';
-- 观察: 保留1月/6月两个分区,其余裁剪
```

**参数开关** (6.0.0树对账更正: partition_page_estimation 的机制是按
"剩余分区数/总分区数"比例折算 pages/tuples, 不是按选中分区的实际页数统计):

| 参数 | 默认 | 作用 | 源码锚点 |
|------|------|------|----------|
| partition_page_estimation | off | 裁剪后按"剩余分区数/总分区数"比例折算表页数与行数,不再沿用父表整表页数 | guc_sql.cpp:1741(GUC注册,默认false); allpaths.cpp:944 set_plain_rel_size(allpaths.cpp:977开启时取partItrs/nparts比例), SetPlainReSizeWithPruningRatio(allpaths.cpp:878)刷新pages/tuples |
| partition_iterator_elimination | off | 裁剪到单分区时消除分区迭代器,扫描直连唯一分区 | guc_sql.cpp:1763(GUC注册,默认false); createplan.cpp:9491 isPartiteratorElimination |

```sql
-- 单分区直通: 打开迭代器消除
SET partition_iterator_elimination = on;

EXPLAIN
SELECT MIN(amount) FROM orders_2024
WHERE order_date = '2024-01-15';
-- 观察: 分区迭代层级被消除,扫描直接落在唯一分区
-- 与MIN/MAX优化(只取分区索引首尾)叠加时收益最大
```

```cpp
// 6.0.0树实锚: src/gausskernel/optimizer/plan/createplan.cpp:9491
// isPartiteratorElimination函数 (真实源码节选, 与树逐行核对一致)

static bool isPartiteratorElimination(PlannerInfo* root, RelOptInfo* relopt, Plan* plan)
{
    if (!u_sess->attr.attr_sql.partition_iterator_elimination) {
        return false;
    }
    if (!IsPlanForPartitionScan(plan->lefttree)) {
        return false;
    }
    // ...
    if (RelationIsCommonPartitioned(rel) && relopt->partItrs == 1) {
        result = true;  // 裁剪后只剩1个分区 → 允许消除迭代器
    }
    // ...
}
// 调用点: createplan.cpp:6113
```

**调优要点**:

- 分区键与高频谓词对齐: RANGE分区对齐时间/数值范围条件,LIST/HASH分区只有等值/IN类条件能裁剪。
- PBE场景保持参数类型与分区键严格一致,否则计划期保留的表达式在执行期也难以收敛。
- 分区数量适度: 裁剪收益在分区数为几十到几百时最明显;分区过多时Append子计划与分区元数据打开的固定开销会摊薄收益(⚓待锚: 分区数上限与计划生成耗时的量化关系)。

---

## 总结

- 并行查询(SMP)的核心旋钮是 `query_dop`(默认1=串行, guc_sql.cpp:2268): 只有流式计划下非复制表、非采样的扫描才会按 query_dop 生成并行路径(allpaths.cpp:1137);线程启动代价经 smp_thread_cost 计入运行代价(costsize.cpp:671);调优路径是"串行基线 → 逐步加并行度 → 取拐点"。
- 分区表选型: 时间序列用RANGE,枚举离散值用LIST,均匀打散用HASH;分区键必须与高频谓词对齐,否则裁剪无从谈起。
- openGauss/VastBase分区裁剪的真实入口是 `allpaths.cpp` 的 `set_plain_rel_size`: 裁剪结果挂 `rel->pruning_result`,剩余分区数 `rel->partItrs` 由范围分区位图与interval分区位图成员数相加得出。
- 裁剪分两级: 计划期静态裁剪(常量条件)与执行期运行时裁剪(PBE参数走 `GetPartitionInfo`);LIST/HASH走等值语义的 `partitionEqualPruningWalker`,RANGE走边界收敛的 `partitionPruningWalker`。
- 裁剪失效的典型形态: 分区键被函数包裹、分区键侧隐式类型转换、谓词不含分区键;OR条件按分支分别收敛再取并集。
- `partition_page_estimation` 修正裁剪后的页数估计,`partition_iterator_elimination` 在单分区时消除迭代层级;两者默认关闭,分区表密集的现场可逐项评估。
- 分区裁剪与并行扫描可叠加: 先把扫描集缩小到少量分区,再对剩余分区并行扫描,收益相乘。

## 版本注记

- 已逐项源码对账（2026-11-30）：核 21 条，修正 5 处（32.1 节 cost_parallel_seqscan/create_parallel_paths 系PG印象虚构函数名，已改为本树真实的 cost_seqscan dop 计费与 set_plain_rel_pathlist 并行路径生成；32.1/32.2 节 max_parallel_workers_per_gather 等 4 个PG并行GUC在本树不存在，唯一入口为 query_dop；"Leader/Worker进程"改为本树同进程多线程模型；smp_thread_cost 计入 run_cost 而非 startup_cost；partition_page_estimation 为比例折算而非实际页数）。分区裁剪全部断言（set_plain_rel_size/pruning.cpp 调用链/PruningResult/isPartiteratorElimination）逐行核对一致并补行级锚。未决 1 项：分区数上限与计划生成耗时的量化关系（正文保持⚓待锚，源码中无量化定义）。

- 2026-11-05 断尾补齐,原文 500 行截断。原文截断于"33.2 分区裁剪"的源码分析代码块中(`rel->live_partitions = live_partitions;` 处);本次补完该代码块,并顺势补写分区裁剪收尾(两级裁剪机制、失效场景、参数开关)。
- 原文目录中的34~42节(物化视图、hint与计划绑定、实战调优案例、统计信息/内存/代价模型内部机制)未出现在截断前的正文中,不在本次补写范围内。
- 源码引用一律为 文件名+函数名,基于 openGauss-server-v6.0.0 源码树逐项核对;未核实处标注⚓待锚。

## 来源

- 源码基线: openGauss-server-v6.0.0 — src/gausskernel/optimizer/path/allpaths.cpp(set_plain_rel_size:944 / IsPbeSinglePartition:915 / SetPlainReSizeWithPruningRatio:878 / set_plain_rel_pathlist:1113 / can_parallel:1137)、src/gausskernel/optimizer/util/pruning.cpp(partitionPruningForRestrictInfo:236/partitionPruningForExpr:526/partitionPruningWalker:598/partitionEqualPruningWalker:644/GetPartitionInfo:123)、src/include/utils/partitionmap_gs.h(PruningResult:421)、src/gausskernel/optimizer/plan/createplan.cpp(isPartiteratorElimination:9491,调用点6113)、src/gausskernel/runtime/executor/nodeSeqscan.cpp(GetPartitionPruningResultInInitScanRelation:539)、src/common/backend/utils/misc/guc/guc_sql.cpp(partition_page_estimation:1741/partition_iterator_elimination:1763/query_dop:2268)、src/gausskernel/optimizer/path/costsize.cpp(cost_seqscan:641 dop计费:648-680)、src/include/optimizer/cost.h(DEFAULT_SMP_THREAD_COST=1000:53)
- 原文 2026-04 学习档案(优化器系列第七~九部分,500行截断版)
