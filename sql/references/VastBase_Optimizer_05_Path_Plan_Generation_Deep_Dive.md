# VastBase/openGauss Path生成与Plan创建超详细深度分析

> 源码版本: openGauss-server-v6.0.0  
> 分析文件: path/*.cpp (20+文件), plan/createplan.cpp (7000+行)  
> 学习目标: 掌握Path节点生成、Plan节点创建的完整流程

---

## 目录

### 第六部分: Path生成与Plan创建
- [28. Path数据结构与继承关系](#28-path数据结构与继承关系)
- [29. 路径生成算法](#29-路径生成算法)
- [30. Plan节点创建](#30-plan节点创建)
- [31. 执行计划生成完整流程](#31-执行计划生成完整流程)

---

## 28. Path数据结构与继承关系

### 28.1 Path基础结构

**源码分析**:

```cpp
// src/include/nodes/relation.h:1128
// Path节点的核心结构 (6.0.0树实录)
// 原档案写的 limit_rows / parallel_degree / parallel_safe / pathorder /
// partOid / prunedParts / parentids 字段在6.0.0树中均不存在;
// 并行度字段实名是 dop(int), 流代价 stream_cost 存在, 另有 hint_value 等 openGauss 扩展。

typedef struct Path {
    NodeTag     type;           // 节点类型

    NodeTag     pathtype;       // T_SeqScan, T_IndexScan, T_NestLoop 等 (NodeTag值)

    RelOptInfo* parent;         // 该路径代表的关系
    PathTarget* pathtarget;     // 投影目标列及代价/宽度
    ParamPathInfo* param_info;  // 参数化信息, 无则NULL

    double      rows;           // 估计输出行数
    double      multiple;
    Cost        startup_cost;   // 启动代价 (输出第一行前的代价)
    Cost        total_cost;     // 总代价 (输出所有行的代价)
    Cost        stream_cost;    // 流式传输代价 (openGauss扩展)

    List*       pathkeys;       // PathKey* 列表 (排序序)
    List*       distribute_keys;// 分布键 (openGauss扩展)
    char        locator_type;
    RemoteQueryExecType exec_type;
    Oid         rangelistOid;
    int         dop;            // 并行度 (SMP, openGauss用dop而非PG的parallel_workers)
    Distribution distribution;
    int         hint_value;     // hint标记 (openGauss扩展, hint路径优先保留)
    double      innerdistinct;
    double      outerdistinct;
} Path;

// 说明: 6.0.0树中没有"PathType枚举"这个类型; 原档案列的 T_SeqScan/T_NestLoop/
// T_NestLoopPath 等都是 src/include/nodes/nodes.h 里 NodeTag 枚举的值,
// pathtype 字段直接取这些 NodeTag 值。
```

**Path类型分类**:

1. **扫描路径 (Scan Paths)**:
   - 顺序扫描无独立结构体, 用基础Path(pathtype=T_SeqScan); 原档案写的 SeqScanPath 在 6.0.0 树中不存在
   - IndexPath: 索引扫描路径 (relation.h:1217)
   - BitmapHeapPath: 位图堆表扫描路径 (relation.h:1263)
   - TidPath: TID扫描路径 (relation.h:1301)
   - SubqueryScanPath: 子查询扫描路径 (relation.h:1315)

2. **连接路径 (Join Paths)**:
   - NestPath: 嵌套循环连接路径 (relation.h:1487, 即 `typedef JoinPath NestPath`, 无附加字段)
   - MergePath: 归并连接路径 (relation.h:1546)
   - HashPath: 哈希连接路径 (relation.h:1566)

3. **修改路径 (Modification Paths)**:
   - T_ModifyTablePath 只是 nodes.h 中的 NodeTag 值; 修改表的实际结构体是 Plan 侧的 ModifyTable (plannodes.h:443), 原档案写的 ModifyTablePath 结构体在 6.0.0 树中不存在

### 28.2 IndexPath结构

**源码分析**:

```cpp
// src/include/nodes/relation.h:1217
// IndexPath: 索引扫描路径 (6.0.0树实录)
// 原档案写的 isjoininner / isjoinouter / is_bitmap 字段与重复的 indexclauses
// ("参数化条件")在6.0.0树中均不存在; 参数化由基础 Path 的 param_info 表达。

typedef struct IndexPath {
    Path        path;           // 基础Path结构

    IndexOptInfo* indexinfo;    // 索引优化信息
    List*       indexclauses;   // 索引子句列表 (RestrictInfo, 隐含AND语义)
    List*       indexquals;     // 索引条件子句 (可下推到索引的实际条件)
    List*       indexqualcols;  // 索引条件列 (与indexquals一一对应, 0基)
    List*       indexorderbys;  // 索引排序子句 (amcanorderbyop索引)
    List*       indexorderbycols;
    int         rulesforindexgen;   // openGauss扩展: 记录命中的改写规则用于路径过滤
    ScanDirection indexscandir; // 扫描方向 (Forward/Backward/NoMovement)
    Cost        indextotalcost;     // 索引侧代价 (位图扫描复用)
    Selectivity indexselectivity;   // 索引选择率 (位图扫描复用)
    bool        is_ustore;          // openGauss扩展: UStore表
} IndexPath;

// IndexOptInfo结构 (relation.h:899, 6.0.0树实录)
// 原档案写的 relid(表OID)/indexopcos/amcanorder/amcanreturn/amcanbitmap 字段
// 在6.0.0树中不存在, 实名分别是 RelOptInfo* rel(回链)/opcintype+sortopfamily/
// sortopfamily系/canreturn/amhasgetbitmap; indpred 是 List* 不是 char*。

typedef struct IndexOptInfo {
    NodeTag     type;

    Oid         indexoid;       // 索引OID
    bool        ispartitionedindex; // openGauss扩展: 分区索引
    Oid         partitionindex;
    Oid         reltablespace;  // 表空间OID (索引的, 非表的)
    RelOptInfo* rel;            // 回链到索引所属表的RelOptInfo

    RelPageType pages;          // 索引页数 (非double)
    double      tuples;         // 索引元组数

    int         ncolumns;       // 索引列数
    int         nkeycolumns;
    int*        indexkeys;      // 索引键 (表列号, 0=表达式列)
    Oid*        indexcollations;// 排序规则OID
    Oid*        opfamily;       // 操作符族OID
    Oid*        opcintype;      // 操作符类输入类型OID
    Oid*        sortopfamily;   // btree操作符族 (可排序时)
    bool*       reverse_sort;
    bool*       nulls_first;
    Oid         relam;          // 索引访问方法OID

    RegProcedure amcostestimate;

    List*       indexprs;       // 表达式列的表达式
    List*       indpred;        // 索引谓词 (部分索引, List*)

    List*       indextlist;     // 索引目标列表

    bool        isGlobal;       // openGauss扩展: 全局分区索引
    bool        predOK;         // 谓词与查询匹配
    bool        unique;         // 是否唯一索引
    bool        immediate;      // 是否立即约束
    bool        hypothetical;
    bool        canreturn;      // 是否支持仅索引扫描 (原档案写amcanreturn)
    bool        amcanorderbyop;
    bool        amoptionalkey;
    bool        amsearcharray;
    bool        amsearchnulls;
    bool        amhasgettuple;
    bool        amhasgetbitmap; // 是否支持位图扫描 (原档案写amcanbitmap)
    List*       indrestrictinfo;
} IndexOptInfo;
```

**实际应用**:

```sql
-- 创建测试表和索引
CREATE TABLE index_test (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    email VARCHAR(200)
);

CREATE INDEX idx_name ON index_test(name);
CREATE INDEX idx_age ON index_test(age);

ANALYZE index_test;

-- 查询: 使用name索引
EXPLAIN
SELECT * FROM index_test WHERE name = 'John';

-- Path节点生成流程:
-- 1. 考虑所有可用索引 (idx_name, idx_age, index_test_pkey)
-- 2. 对每个索引，检查是否可用于查询条件
-- 3. 生成多个IndexPath:
--    - IndexPath1: 使用idx_name (WHERE name = 'John')
--    - IndexPath2: 使用index_test_pkey (但不匹配条件)
-- 4. 计算每个IndexPath的代价
-- 5. 选择代价最小的路径

-- 查看代价估算
EXPLAIN
SELECT * FROM index_test WHERE name = 'John';

-- 输出示例:
-- Index Scan using idx_name on index_test  (cost=0.00..8.27 rows=1)
--   Index Cond: (name = 'John'::varchar)
--
-- cost=0.00..8.27: 
--   startup_cost = 0.00 (索引扫描从索引根部开始)
--   total_cost = 8.27 (包括索引扫描 + 堆表访问)
-- rows = 1: 估计返回1行
```

### 28.3 JoinPath结构

**源码分析**:

```cpp
// src/include/nodes/relation.h:1464
// JoinPath: 连接路径的基类 (6.0.0树实录)
// 原档案写的 outer_path / inner_path "旧字段"在6.0.0树中不存在。

typedef struct JoinPath {
    Path        path;           // 基础Path结构

    JoinType    jointype;       // JOIN_INNER, JOIN_LEFT, JOIN_FULL, etc.
    bool        inner_unique;   // 内表每个外表元组至多匹配一条

    Path*       outerjoinpath;  // 外表路径
    Path*       innerjoinpath;  // 内表路径

    List*       joinrestrictinfo;// 连接限制信息 (RestrictInfo)

    int         skewoptimize;   // 倾斜优化标记 (openGauss扩展, int非bool)
} JoinPath;

// NestPath: 嵌套循环连接路径 (relation.h:1487)
// 6.0.0树实录: typedef JoinPath NestPath; 原档案写的附加字段
// inner_path / join_clause 不存在, 嵌套循环无需特殊字段。

// MergePath: 归并连接路径 (relation.h:1546, 6.0.0树实录)
// 原档案写的 mergeclauses / outer_pathkeys / inner_pathkeys 字段名
// 在6.0.0树中不存在, 实名为 path_mergeclauses / outersortkeys / innersortkeys。
typedef struct MergePath {
    JoinPath    jpath;
    List*       path_mergeclauses;  // 归并子句
    List*       outersortkeys;      // 外表显式排序键 (NIL=已有序)
    List*       innersortkeys;      // 内表显式排序键 (NIL=已有序)
    bool        skip_mark_restore;  // 是否跳过标记恢复
    bool        materialize_inner;  // 内表是否加Materialize
    OpMemInfo   outer_mem_info;     // openGauss扩展: 外表排序内存信息
    OpMemInfo   inner_mem_info;
    OpMemInfo   mat_mem_info;
} MergePath;

// HashPath: 哈希连接路径 (relation.h:1566, 6.0.0树实录)
// 原档案写的 hashclauses / inner_path / skewable 字段在6.0.0树中不存在:
// 哈希子句实名 path_hashclauses, 倾斜优化挂在JoinPath.skewoptimize,
// 内表路径即基础结构的 innerjoinpath。
typedef struct HashPath {
    JoinPath    jpath;
    List*       path_hashclauses;   // 哈希子句
    int         num_batches;        // 预期批数
    OpMemInfo   mem_info;           // openGauss扩展: 哈希表内存信息
    double      joinRows;
} HashPath;
```

**实际应用**:

```sql
-- 创建测试表
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100),
    dept_id INT
);

CREATE TABLE departments (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(100)
);

-- 插入数据
INSERT INTO employees 
SELECT generate_series(1, 10000), 
       'employee_' || generate_series(1, 10000),
       (random() * 100)::int;

INSERT INTO departments 
SELECT generate_series(1, 100), 
       'department_' || generate_series(1, 100);

ANALYZE employees, departments;

-- 查询: JOIN
EXPLAIN
SELECT * FROM employees e
JOIN departments d ON e.dept_id = d.dept_id;

-- Path节点生成流程:
-- 1. 生成外表路径 (employees):
--    - SeqScanPath: 顺序扫描employees
--    - IndexPath: 可能使用dept_id索引 (如果有)
--
-- 2. 生成内表路径 (departments):
--    - SeqScanPath: 顺序扫描departments
--    - IndexPath: 使用dept_id主键
--
-- 3. 生成连接路径:
--    - NestPath:
--      outer = SeqScan(employees)
--      inner = IndexScan(departments using dept_id_pkey)
--      jointype = JOIN_INNER
--
--    - MergePath:
--      outer = Sort(employees by dept_id)
--      inner = IndexScan(departments by dept_id_pkey)
--      mergeclauses = (e.dept_id = d.dept_id)
--
--    - HashPath:
--      outer = SeqScan(employees)
--      inner = SeqScan(departments)
--      hashclauses = (e.dept_id = d.dept_id)
--
-- 4. 计算每个连接路径的代价:
--    - NestPath cost = outer_cost + (outer_rows * inner_cost)
--    - MergePath cost = outer_cost + inner_cost + sort_cost
--    - HashPath cost = outer_cost + inner_cost + hash_build_cost
--
-- 5. 选择代价最小的路径

-- 查看执行计划
EXPLAIN
SELECT * FROM employees e
JOIN departments d ON e.dept_id = d.dept_id;

-- 可能的输出:
-- Hash Join  (cost=250.00..350.00 rows=10000)
--   Hash Cond: (e.dept_id = d.dept_id)
--   ->  Seq Scan on employees e  (cost=0.00..150.00 rows=10000)
--   ->  Hash  (cost=50.00..50.00 rows=100)
--        ->  Seq Scan on departments d  (cost=0.00..50.00 rows=100)
--
-- 或者:
-- Nested Loop  (cost=0.00..450.00 rows=10000)
--   Join Filter: (e.dept_id = d.dept_id)
--   ->  Seq Scan on employees e  (cost=0.00..150.00 rows=10000)
--   ->  Index Scan using departments_pkey on departments d  (cost=0.00..0.03 rows=1)
--        Index Cond: (dept_id = e.dept_id)
```

---

## 29. 路径生成算法

### 29.1 扫描路径生成

**源码分析**:

```cpp
// 6.0.0树实锚: src/gausskernel/optimizer/plan/initsplan.cpp:77
// 原档案写该函数在 allpaths.cpp, 6.0.0树中实为 plan/initsplan.cpp
// add_base_rels_to_query函数 (骨架与原档案一致, 补NULL分支)

void add_base_rels_to_query(PlannerInfo* root, Node* jtnode)
{
    if (jtnode == NULL)
        return;
    if (IsA(jtnode, RangeTblRef)) {
        // 基础关系
        int varno = ((RangeTblRef*) jtnode)->rtindex;
        (void)build_simple_rel(root, varno, RELOPT_BASEREL);
    }
    else if (IsA(jtnode, FromExpr)) {
        // FROM表达式
        FromExpr* f = (FromExpr*) jtnode;
        foreach(l, f->fromlist) {
            add_base_rels_to_query(root, lfirst(l));
        }
    }
    else if (IsA(jtnode, JoinExpr)) {
        // JOIN表达式
        JoinExpr* j = (JoinExpr*) jtnode;
        add_base_rels_to_query(root, j->larg);
        add_base_rels_to_query(root, j->rarg);
    }
}

// build_simple_rel函数 (6.0.0树实锚: src/gausskernel/optimizer/util/relnode.cpp:172)
// 原档案写该函数在 allpaths.cpp 且为三参数; 6.0.0树中实为 relnode.cpp,
// 多一个 Bitmapset* parent 参数。真实骨架:
RelOptInfo* build_simple_rel(
    PlannerInfo* root,
    int relid,
    RelOptKind reloptkind,
    Bitmapset* parent)
{
    // simple_rel_array 在查询初始化时按 simple_rel_array_size 统一分配,
    // 这里只做越界断言与重复创建报错, 不再动态扩容
    RangeTblEntry* rte = root->simple_rte_array[relid];

    RelOptInfo* rel = makeNode(RelOptInfo);
    rel->reloptkind = reloptkind;
    rel->relids = bms_make_singleton(relid);
    rel->relid = relid;
    rel->rtekind = rte->rtekind;
    rel->pruning_result = NULL;   // 分区裁剪结果 (openGauss扩展)
    rel->partItrs = -1;

    root->simple_rel_array[relid] = rel;
    return rel;
}

// make_rel_from_joinlist函数 (6.0.0树实锚: allpaths.cpp:3149, static)
// 原档案写的"for循环逐层调join_search_one_level"骨架与树不符:
// 真实实现是先递归joinlist收集initial_rels, 再按geqo_threshold二选一:
static RelOptInfo* make_rel_from_joinlist(PlannerInfo* root, List* joinlist)
{
    levels_needed = list_length(joinlist);

    foreach (jl, joinlist) {
        // RangeTblRef → find_base_rel; 子List → 递归本函数; 结果收进 initial_rels
    }

    if (levels_needed == 1)
        return (RelOptInfo*)linitial(initial_rels);

    root->initial_rels = initial_rels;
    if (u_sess->attr.attr_sql.enable_geqo && levels_needed >= u_sess->attr.attr_sql.geqo_threshold)
        return geqo(root, levels_needed, initial_rels);
    else
        return standard_join_search(root, levels_needed, initial_rels);
    // 逐层枚举在 standard_join_search (allpaths.cpp:3244) 内部进行
}
```

### 29.2 索引路径生成

**源码分析**:

```cpp
// 6.0.0树实锚: src/gausskernel/optimizer/path/indxpath.cpp:209
// create_index_paths函数 (原档案写的 consider_indexed_clauses /
// consider_index_only_scan 两个函数在6.0.0树中不存在, 真实骨架如下)

void create_index_paths(PlannerInfo* root, RelOptInfo* rel)
{
    // 遍历所有索引
    foreach(lc, rel->indexlist) {
        IndexOptInfo* index = (IndexOptInfo*) lfirst(lc);

        // 1. 关系条件归类到索引列 (indxpath.cpp:146 match_clauses_to_index)
        match_clauses_to_index(index, rel->baserestrictinfo, &rclauseset);

        // 2. 普通IndexPath + 仅索引扫描判定都在 get_index_paths 内
        //    (indxpath.cpp:748 → build_index_paths:897 → create_index_path)
        get_index_paths(root, rel, index, &rclauseset, &bitindexpaths);

        // 3. JOIN参数化/位图连接路径 (indxpath.cpp:478)
        consider_index_join_clauses(root, rel, index, &rclauseset, &jclauseset, &eclauseset, &bitjoinpaths);
    }

    // 每个索引能生成多少条路径取决于:
    // - 索引条件能匹配到第几列 (前缀匹配)
    // - 索引序能否被ORDER BY利用 (免排序的pathkeys)
    // - 是否作为参数化内表 (JOIN外表传参)
    // 生成的路径最终都要经过add_path筛选 (见29.3)
}
```

真实源码 (indxpath.cpp / create_index_paths, indxpath.cpp:209) 的骨架与上面一致: `match_clauses_to_index` (indxpath.cpp:146声明, 归类条件) 先把关系条件按索引列归类, `get_index_paths` (indxpath.cpp:748) → `build_index_paths` (indxpath.cpp:897) 拼出普通IndexPath并调 `create_index_path` 定稿 (实现在 pathnode.cpp:2357, 不在 indxpath.cpp); 仅索引扫描的可行性判定在 `check_index_only` (indxpath.cpp:2013)。原档案写判定条件是"目标列全部包含在索引中且无需回表取可见性", 6.0.0 树实为三个条件: enable_indexonlyscan 开启(或hint指定, indxpath.cpp:2022)、`index->canreturn` 为真、reltarget 与 baserestrictinfo 涉及的列全部包含在索引列中 (indxpath.cpp:2047-2071); 可见性占比不影响可行性判定, 只在代价估算中体现。JOIN参数化路径由 `consider_index_join_clauses` (indxpath.cpp:478) 处理。

### 29.3 add_path与路径竞争规则

路径生成的最后一步是竞争: 每条新路径都要与pathlist中的存量路径比一场, 被支配的当场淘汰, 否则这个列表会指数膨胀。

**源码分析**:

```cpp
// 6.0.0树实锚: src/gausskernel/optimizer/util/pathnode.cpp:1607
// 函数: add_path (compare_path_costs_fuzzily 在 pathnode.cpp:468;
// FUZZY_FACTOR=1.01 与 SMALL_FUZZY_FACTOR=1.0000000001 定义在
// src/include/optimizer/pathnode.h:24-25)

void add_path(PlannerInfo* root, RelOptInfo* parent_rel, Path* new_path)
{
    bool accept_new = true;

    // 对每条旧路径做四个维度的比较:
    for (每条old_path) {
        // 维度1: 代价 (模糊比较, 容差1%) (pathnode.cpp:1680)
        // FUZZY_FACTOR = 1.01: 代价差在1%以内视为"相等"
        // 目的: 抑制浮点舍入导致的计划抖动
        costcmp = compare_path_costs_fuzzily(new_path, old_path, FUZZY_FACTOR);

        // 维度2: pathkeys (排序序)
        // 注意: 参数化路径视为无pathkeys (param_info != NULL → NIL)
        // (pathnode.cpp:1656 new_path侧 / :1677 old_path侧)
        keyscmp = compare_pathkeys(new_path_pathkeys, old_path_pathkeys);

        // 维度3: 参数化范围 (需要外部提供哪些表的信息) (pathnode.cpp:1691)
        outercmp = bms_subset_compare(PATH_REQ_OUTER(new_path), PATH_REQ_OUTER(old_path));

        // 维度4: 行数估计
        // (选择率不同→rows不同, 行数是最后的决胜维度)

        // 支配规则:
        // ① 代价模糊相等 (COSTS_EQUAL, pathnode.cpp:1693):
        //    pathkeys/参数化/rows全面不差 → 淘汰对方
        // ② 新路径代价更优 (COSTS_BETTER1, pathnode.cpp:1745):
        //    只要pathkeys不更差、参数化不更宽、rows不更多 → 淘汰旧路径
        // ③ 新路径代价更差 (COSTS_BETTER2, pathnode.cpp:1753):
        //    对称地, 旧路径支配新路径 → 新路径被拒收
        // ④ 四个维度完全打平 (pathnode.cpp:1732):
        //    用极小容差SMALL_FUZZY_FACTOR(1.0000000001)决胜,
        //    仍平则保留旧路径 (保证平台间计划稳定)
    }

    // 收留的新路径按total_cost升序插入pathlist (代价最低的永远在队首)
    // (pathnode.cpp:1835 insert_after / :1866 lcons)
    // openGauss/VastBase特有:
    // - AddPathPreCheck: 建路径前先做预检, 明显没戏的直接不建
    //   (pathnode.cpp:1505定义, :1623调用; 建前预检的姊妹函数是
    //   add_path_precheck, pathnode.cpp:1901)
    // - hint: set_hint_value/set_index_hint_value (pathnode.cpp:1629-1637),
    //   hint指定路径优先保留; 插入位次还比较 hint_value (pathnode.cpp:1836)
    // - plan_mode_seed != OPTIMIZE_PLAN时(随机计划模式)不做竞争直接插入
    //   (pathnode.cpp:1650-1653)
    // - 流计划模式下分布键不同的路径都保留, 不互相淘汰
    //   (pathnode.cpp:1786-1801 equal_distributekey判定, :1843-1851
    //   eq_diskey为假时既不淘汰旧路径也强制收留新路径)
}
```

**竞争实例: 排序路径的经典对局**:

```sql
-- 场景: index_test(name上有索引 idx_name), 查询带ORDER BY + LIMIT
EXPLAIN
SELECT * FROM index_test ORDER BY name LIMIT 10;

-- 参与竞争的路径:
-- 路径A: SeqScan + Sort
--   total_cost较低? 不一定, 但排序要全量读
-- 路径B: IndexScan using idx_name
--   pathkeys有序(免Sort), LIMIT只需取前10行就停
--
-- total_cost维度A可能占优, pathkeys维度B占优 → 两条都保留
-- LIMIT节点优先看cheapest_startup_path → B几乎必然胜出
--
-- 这解释了一个常见现象: 带LIMIT的查询选中了total_cost更高的索引扫描,
-- 不是估算错了, 是startup_cost与pathkeys在起作用
```

**竞争的收口: set_cheapest**:

```text
每个RelOptInfo的pathlist稳定后, set_cheapest (pathnode.cpp:602) 选出:
- cheapest_startup_path: 启动代价最低 (LIMIT/EXISTS类查询优先)
- cheapest_total_path:   总代价最低 (常规选择)
上层JOIN枚举只拿这两条(及参数化路径)参与组合,
所以add_path裁剪的质量直接决定整个搜索的质量
```

与JOIN搜索的衔接: standard_join_search (allpaths.cpp:3244) 逐层调join_search_one_level (joinrels.cpp:55) → make_join_rel (joinrels.cpp:555) → add_paths_to_joinrel (joinpath.cpp:121), 每个joinrel的pathlist都靠add_path收敛 — 全链路是同一套竞争规则。

---

## 总结

- Path是Plan的候选形态: 扫描路径(SeqScan/IndexPath/BitmapHeapPath)、连接路径(NestPath/MergePath/HashPath), 生成期只算代价不真正分配执行器资源。
- 扫描路径入口add_base_rels_to_query→build_simple_rel; 索引路径入口create_index_paths: match_clauses_to_index归类条件, build_index_paths/create_index_path拼路径, check_index_only判定仅索引扫描可行性。
- add_path是路径竞争的裁判, 比较四维度: 代价(1%模糊容差)、pathkeys、参数化范围、rows。
- 支配规则核心: 新路径要淘汰旧路径, 必须在所有维度不差且至少一个维度更好; 完全打平用极小容差决胜并保留旧路径(计划稳定)。
- startup_cost与total_cost是两条独立的优胜线: LIMIT/EXISTS类查询看cheapest_startup_path, 这就是"带LIMIT选中高total_cost索引扫描"的原因。
- 参数化路径视为无pathkeys; 参数化范围互不为子集的路径互不支配, 都保留。
- openGauss/VastBase扩展: AddPathPreCheck预检、hint优先、随机计划模式跳过竞争、流计划下分布键不同的路径共存。
- 搜索全链路: standard_join_search → join_search_one_level → make_join_rel → add_paths_to_joinrel → add_path, 每层joinrel的pathlist都由add_path收敛。

## 版本注记

- 已逐项源码对账（2026-11-30）：核 24 条，修正 15 处（28.1 Path 结构体不实字段与"PathType枚举"、28.2 IndexPath/IndexOptInfo 不实字段、28.3 JoinPath/NestPath/MergePath/HashPath 字段名、29.1 add_base_rels_to_query 与 build_simple_rel 位置及签名、make_rel_from_joinlist 主体、29.2 create_index_paths 伪码与 check_index_only 判定条件、create_index_path 实际位置），其余断言全部核实为真并补行级锚。

- 2026-11-05 断尾补齐: 本篇原文在500行处截断(截于29.2节create_index_paths代码块中间一行未写完), 本次顺接补完该代码块并收尾29.2节, 按第29章脉络补写29.3节"add_path与路径竞争规则"。
- 原目录第30节(Plan节点创建)、第31节(执行计划生成完整流程)的原文未随截断保留, 不虚构重建; 29.3结尾以一段文字带过与JOIN搜索链路的衔接。

## 来源

- 源码基线: openGauss-server-v6.0.0。本篇引用: src/gausskernel/optimizer/util/pathnode.cpp(add_path:1607 / AddPathPreCheck:1505 / add_path_precheck:1901 / compare_path_costs_fuzzily:468 / set_cheapest:602 / create_index_path:2357), src/include/optimizer/pathnode.h(FUZZY_FACTOR=1.01:24 / SMALL_FUZZY_FACTOR=1.0000000001:25), src/gausskernel/optimizer/path/indxpath.cpp(create_index_paths:209 / match_clauses_to_index:146 / get_index_paths:748 / build_index_paths:897 / check_index_only:2013 / consider_index_join_clauses:478), src/gausskernel/optimizer/plan/initsplan.cpp(add_base_rels_to_query:77), src/gausskernel/optimizer/util/relnode.cpp(build_simple_rel:172), src/gausskernel/optimizer/path/allpaths.cpp(make_rel_from_joinlist:3149 / standard_join_search:3244), src/gausskernel/optimizer/path/joinrels.cpp(join_search_one_level:55 / make_join_rel:555), src/gausskernel/optimizer/path/joinpath.cpp(add_paths_to_joinrel:121), src/include/nodes/relation.h(Path:1128 / IndexOptInfo:899 / IndexPath:1217 / JoinPath:1464 / NestPath:1487 / MergePath:1546 / HashPath:1566)。
- 本篇原文: 2026-04 学习档案(VastBase/openGauss Path生成与Plan创建超详细深度分析)。
