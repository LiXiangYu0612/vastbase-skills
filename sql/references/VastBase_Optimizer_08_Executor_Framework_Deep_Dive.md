# VastBase/openGauss 优化器执行器接口与并行执行深度分析

> 源码版本: openGauss-server-v6.0.0  
> 聚焦: 执行器接口、并行执行机制、执行节点详解

---

## 目录

### 第八部分: 执行器架构
- [43. 执行器框架与接口](#43-执行器框架与接口)
- [44. 执行节点详解](#44-执行节点详解)
- [45. 表达式计算与求值](#45-表达式计算与求值)
- [46. 并行执行机制](#46-并行执行机制)

---

## 43. 执行器框架与接口

### 43.1 执行器整体架构

**核心数据结构**:

```cpp
// src/include/nodes/execnodes.h
// EState: 执行器状态

typedef struct EState {
    NodeTag     type;
    
    // 查询计划
    Plan*       es_plannedstmt;    // 查询计划树
    
    // 查询描述符
    QueryDesc*  es_queryDesc;      // 查询描述符
    
    // 结果元组
    TupleTableSlot* es_result_tuple_slot;  // 结果元组槽
    
    // 目标列表
    List*       es_expr_ctx;       // 表达式上下文列表
    
    // 内存上下文
    MemoryContext es_query_cxt;    // 查询内存上下文
    MemoryContext es_per_tuple_memory_context;  // 每元组内存上下文
    
    // 执行状态
    int         es_direction;      // 扫描方向
    bool        es_instrument;     // 是否 instrumentation
    
    // 统计信息
    Instrumentation* es_instrument; // 执行统计信息
    
    // 其他
    void*       es_junkFilter;     // junk filter
    List*       es_trig_target_relids;  // 触发器目标关系
    
} EState;

// src/include/nodes/execnodes.h
// TupleTableSlot: 元组槽 (元组容器)

typedef struct TupleTableSlot {
    NodeTag     type;
    
    // 元组数据
    HeapTuple   tts_tuple;         // HeapTuple (row-store)
    MinimalTuple tts_mintuple;     // MinimalTuple (compressed)
    
    // 元组描述符
    TupleDesc   tts_tupleDescriptor; // 元组描述符
    
    // 值数组
    Datum*      tts_values;        // Datum数组
    bool*       tts_isnull;        // NULL标记数组
    
    // 标志位
    bool        tts_shouldFree;    // 是否应该释放元组
    bool        tts_shouldFreeMin; // 是否应该释放MinimalTuple
    bool        tts_isempty;       // 是否为空
    
    // 缓冲区
    Buffer      tts_buffer;        // 磁盘缓冲区
    
    // 虚拟元组
    HeapTuple   tts_tupleHeader;   // 元组头部
    
} TupleTableSlot;

// ExprContext: 表达式上下文
typedef struct ExprContext {
    NodeTag     type;
    
    // 元组槽
    TupleTableSlot* ecxt_scantuple;    // 扫描元组
    TupleTableSlot* ecxt_innertuple;   // 内表元组
    TupleTableSlot* ecxt_outertuple;   // 外表元组
    
    // 值数组
    Datum*      ecxt_per_tuple_memory; // 每元组内存
    MemoryContext ecxt_per_tuple_memory_context;
    
    // 参数
    ParamListInfo ecxt_param_list_info; // 参数列表
    
    // 其他
    Datum       ecxt_aggvalues;     // 聚合值
    bool*       ecxt_aggnulls;      // 聚合NULL标记
    
} ExprContext;
```

> 修正说明(2026-11-30 对账): 上面三个结构为教学简化,不能按原样在 6.0.0 树中检索到。真实定义:
> EState 在 `src/include/nodes/execnodes.h:617`,字段为 es_direction(ScanDirection)/es_snapshot/es_range_table/es_plannedstmt/es_junkFilter/es_output_cid/es_result_relations/es_query_cxt/es_const_query_cxt(es_const_query_cxt 为 openGauss 增补)等;**没有** es_queryDesc、es_result_tuple_slot、es_expr_ctx、es_per_tuple_memory_context 字段;es_direction 不是 int;es_instrument 是 `int`(InstrumentOption 位掩码,execnodes.h:677),不是 Instrumentation*;触发器字段名为 es_trig_target_relations。
> TupleTableSlot 真实定义在 `src/include/executor/tuptable.h:137`(不在 execnodes.h),字段含 tts_flags/tts_nvalid/tts_tam_ops(TableAm 路由)/tts_tuple/tts_tupleDescriptor/tts_mcxt/tts_buffer/tts_values/tts_isnull/tts_mintuple;没有 tts_shouldFree/tts_shouldFreeMin/tts_isempty 成员(状态收进 tts_flags 位),也没有 tts_tupleHeader。
> ExprContext 真实定义在 execnodes.h:150,字段为 ecxt_scantuple/ecxt_innertuple/ecxt_outertuple/ecxt_per_query_memory/ecxt_per_tuple_memory/ecxt_param_exec_vals/ecxt_param_list_info/ecxt_aggvalues/ecxt_aggnulls 等;没有 ecxt_per_tuple_memory_context 字段;另带向量引擎扩展字段(ecxt_scanbatch/ecxt_innerbatch/ecxt_outerbatch/ecxt_aggbatch 等)。

**执行流程**:

```cpp
// src/gausskernel/executor/execMain.cpp
// standard_ExecutorStart函数

void standard_ExecutorStart(QueryDesc* queryDesc, int eflags)
{
    EState* estate = NULL;
    Plan* plan = queryDesc->plannedstmt->planTree;
    
    // 1. 创建EState
    estate = CreateExecutorState();
    estate->es_plannedstmt = queryDesc->plannedstmt;
    estate->es_queryDesc = queryDesc;
    
    // 2. 初始化表达式上下文
    estate->es_expr_ctx = CreateExprContext(estate);
    
    // 3. 初始化计划节点
    ExecInitNode(plan, estate, eflags);
    
    // 4. 初始化结果元组槽
    estate->es_result_tuple_slot = MakeTupleTableSlot();
    set_slot_tts_tupleDescriptor(estate->es_result_tuple_slot, queryDesc->tupDesc);
    
    queryDesc->estate = estate;
}

// src/gausskernel/executor/execMain.cpp
// standard_ExecutorRun函数

void standard_ExecutorRun(QueryDesc* queryDesc, ScanDirection direction, uint64 count)
{
    EState* estate = queryDesc->estate;
    Plan* plan = queryDesc->plannedstmt->planTree;
    
    // 设置执行方向
    estate->es_direction = direction;
    
    // 执行计划节点
    ExecutePlan(estate, plan, direction, count);
}

// src/gausskernel/executor/execMain.cpp
// ExecutePlan函数

void ExecutePlan(EState* estate, Plan* plan, ScanDirection direction, uint64 count)
{
    TupleTableSlot* slot = NULL;
    uint64 current_count = 0;
    
    // 循环执行计划节点
    for (;;) {
        // 1. 重置每元组内存
        ResetExprContext(estate->es_expr_ctx);
        
        // 2. 执行计划节点,获取一个元组
        slot = ExecProcNode(plan);
        
        // 3. 检查是否结束
        if (TupIsNull(slot)) {
            break;
        }
        
        // 4. 处理元组
        if (estate->es_result_relation != NULL) {
            // DML操作 (INSERT/UPDATE/DELETE)
            Insert/Delete/Update...
        } else {
            // SELECT操作
            SendResultToClient(slot);
        }
        
        // 5. 检查计数限制
        current_count++;
        if (count != 0 && current_count >= count) {
            break;
        }
    }
}

// src/gausskernel/executor/execMain.cpp
// standard_ExecutorEnd函数

void standard_ExecutorEnd(QueryDesc* queryDesc)
{
    EState* estate = queryDesc->estate;
    Plan* plan = queryDesc->plannedstmt->planTree;
    
    // 1. 释放计划节点
    ExecEndNode(plan);
    
    // 2. 释放表达式上下文
    FreeExprContext(estate->es_expr_ctx);
    
    // 3. 释放EState
    FreeExecutorState(estate);
    
    queryDesc->estate = NULL;
}
```

> 修正说明(2026-11-30 对账): 上面四段是流程骨架,与 6.0.0 树的真实实现有多处出入,真实文件路径统一为 `src/gausskernel/runtime/executor/execMain.cpp`:
> ① `standard_ExecutorStart`(execMain.cpp:234)创建 EState 后**不直接**给 es_result_tuple_slot 赋槽,而是调用 `InitPlan(queryDesc, eflags)`(execMain.cpp:406),由 InitPlan 内部 `ExecInitNode`(execMain.cpp:1569)初始化计划树并完成槽位与投影的搭建;
> ② `standard_ExecutorRun`(execMain.cpp:579)第三参为 `long count`,不是 uint64;
> ③ `ExecutePlan`(execMain.cpp:2201)是 static 函数,签名为 `(EState*, PlanState*, CmdType operation, bool sendTuples, long numberTuples, ScanDirection, DestReceiver*)`,逐元组前用 `ResetPerTupleExprContext(estate)`(executor.h:606)重置每元组上下文,结果经 DestReceiver 发送,树中不存在 SendResultToClient 这个函数;
> ④ `standard_ExecutorEnd`(execMain.cpp:807)释放走 `ExecEndPlan(queryDesc->planstate, estate)`(而非直接 ExecEndNode)再 `FreeExecutorState`,并清空 queryDesc 的 estate/planstate/tupDesc。

### 43.2 执行节点初始化

**ExecInitNode函数**:

```cpp
// src/gausskernel/runtime/executor/execProcnode.cpp:494
// ExecInitNode函数

PlanState* ExecInitNode(Plan* node, EState* estate, int eflags)
{
    PlanState* result = NULL;

    // 根据节点类型初始化
    switch (nodeTag(node)) {
        case T_SeqScan:
            result = (PlanNode*) ExecInitSeqScan((SeqScan*) node, estate, eflags);
            break;
        
        case T_IndexScan:
            result = (PlanNode*) ExecInitIndexScan((IndexScan*) node, estate, eflags);
            break;
        
        case T_BitmapScan:
            result = (PlanNode*) ExecInitBitmapScan((BitmapScan*) node, estate, eflags);
            break;
        
        case T_TidScan:
            result = (PlanNode*) ExecInitTidScan((TidScan*) node, estate, eflags);
            break;
        
        case T_SubqueryScan:
            result = (PlanNode*) ExecInitSubqueryScan((SubqueryScan*) node, estate, eflags);
            break;
        
        case T_FunctionScan:
            result = (PlanNode*) ExecInitFunctionScan((FunctionScan*) node, estate, eflags);
            break;
        
        case T_ValuesScan:
            result = (PlanNode*) ExecInitValuesScan((ValuesScan*) node, estate, eflags);
            break;
        
        case T_CteScan:
            result = (PlanNode*) ExecInitCteScan((CteScan*) node, estate, eflags);
            break;
        
        case T_WorkTableScan:
            result = (PlanNode*) ExecInitWorkTableScan((WorkTableScan*) node, estate, eflags);
            break;
        
        case T_NestLoop:
            result = (PlanNode*) ExecInitNestLoop((NestLoop*) node, estate, eflags);
            break;
        
        case T_MergeJoin:
            result = (PlanNode*) ExecInitMergeJoin((MergeJoin*) node, estate, eflags);
            break;
        
        case T_HashJoin:
            result = (PlanNode*) ExecInitHashJoin((HashJoin*) node, estate, eflags);
            break;
        
        case T_Material:
            result = (PlanNode*) ExecInitMaterial((Material*) node, estate, eflags);
            break;
        
        case T_Sort:
            result = (PlanNode*) ExecInitSort((Sort*) node, estate, eflags);
            break;
        
        case T_Group:
            result = (PlanNode*) ExecInitGroup((Group*) node, estate, eflags);
            break;
        
        case T_Agg:
            result = (PlanNode*) ExecInitAgg((Agg*) node, estate, eflags);
            break;
        
        case T_Window:
            result = (PlanNode*) ExecInitWindow((Window*) node, estate, eflags);
            break;
        
        case T_Unique:
            result = (PlanNode*) ExecInitUnique((Unique*) node, estate, eflags);
            break;
        
        case T_Hash:
            result = (PlanNode*) ExecInitHash((Hash*) node, estate, eflags);
            break;
        
        case T_SetOp:
            result = (PlanNode*) ExecInitSetOp((SetOp*) node, estate, eflags);
            break;
        
        case T_Limit:
            result = (PlanNode*) ExecInitLimit((Limit*) node, estate, eflags);
            break;
        
        case T_LockRows:
            result = (PlanNode*) ExecInitLockRows((LockRows*) node, estate, eflags);
            break;
        
        case T_Gather:
        case T_GatherMerge:
            result = (PlanNode*) ExecInitGather((Gather*) node, estate, eflags);
            break;

        default:
            ereport(ERROR,
                    (errmsg("unrecognized node type: %d", nodeTag(node))));
            break;
    }

    return result;
}
```

> 修正说明(2026-11-30 对账): ① 真实返回类型为 `PlanState*`(原档案写 PlanNode*);② 树中**没有** T_Gather/T_GatherMerge 分支与 ExecInitGather,对应的并行分发节点是 `T_Stream → ExecInitStream`(execProcnode.cpp:381,实现在 src/gausskernel/process/stream/execStream.cpp:2223);③ default 分支真实报错文案为 "unrecognized node type: %d when initializing executor."(execProcnode.cpp:452);④ 分发表另含向量引擎分支(T_VecToRow/T_RowToVec/T_CStoreScan 等),完整分发见 execProcnode.cpp:494 起的 switch。

---

## 44. 执行节点详解

### 44.1 扫描节点

**SeqScan节点**:

```cpp
// src/gausskernel/runtime/executor/nodeSeqscan.cpp
// SeqScan节点状态(2026-11-30 对账后的真实定义)

// execnodes.h:1876 — SeqScanState 不是独立结构体,就是 ScanState 的别名:
typedef ScanState SeqScanState;
// 扫描节点公共字段在 ScanState 中(execnodes.h:1835):
typedef struct ScanState {
    PlanState ps;                     // 基础PlanState
    Relation ss_currentRelation;      // 当前关系
    TableScanDesc ss_currentScanDesc; // 扫描描述符
    TupleTableSlot* ss_ScanTupleSlot; // 扫描元组槽(注意:是槽,不是HeapTuple)
    ExecScanAccessMtd ScanNextMtd;    // 取元组函数指针(SeqScan挂SeqNext)
    // ...其余为分区/采样/批量扫描等扩展标志
} ScanState;

// ExecInitSeqScan(nodeSeqscan.cpp:1018起,真实流程摘要)
SeqScanState* ExecInitSeqScan(SeqScan* node, EState* estate, int eflags)
{
    SeqScanState* scanstate = makeNode(SeqScanState);
    scanstate->ps.ExecProcNode = ExecSeqScan;      // 挂执行函数
    ExecAssignExprContext(estate, &scanstate->ps); // 每节点表达式上下文
    // 目标列表/qual初始化(ExecInitExpr或Flatten/Recursion变体,视es_is_flt_frame)
    InitScanRelation(scanstate, estate, eflags);   // 打开表(nodeSeqscan.cpp:580)
    //   内部: ExecOpenScanRelation(estate, scanrelid) +
    //   BeginScanRelation(nodeSeqscan.cpp:498)创建扫描描述符
    //   (uheap走UHeapBeginScan,其余走InitBeginScan, nodeSeqscan.cpp:478;
    //    快照经TvChooseScanSnap选择,支持TimeCapsule)
    InitSeqNextMtd(node, scanstate);               // 挂SeqNext
    scan_handler_tbl_init_parallel_seqscan(...);   // SMP并行扫描初始化
    return scanstate;
}

// ExecSeqScan(nodeSeqscan.cpp:395) — 真实实现是委托到通用ExecScan:
static TupleTableSlot* ExecSeqScan(PlanState* state)
{
    SeqScanState* node = castNode(SeqScanState, state);
    if (unlikely(node->scanBatchMode))
        return (TupleTableSlot *)SeqNextBatchMode(node);
    return ExecScan((ScanState *) node, node->ScanNextMtd, (ExecScanRecheckMtd) SeqRecheck);
}
// 通用ExecScan在execScan.cpp:108: 循环 ExecScanFetch(取元组) → ExecQual过滤 → 命中返回;
// SeqNext(nodeSeqscan.cpp:252)负责从ss_currentScanDesc取下一个元组

// ExecEndSeqScan(nodeSeqscan.cpp) — 真实流程摘要:
//   ExecFreeExprContext + ExecClearTuple(结果槽/扫描槽) +
//   scan_handler_tbl_endscan(ss_currentScanDesc)(nodeSeqscan.cpp:1256) +
//   ExecCloseScanRelation(ss_currentRelation)
```

> 修正说明(2026-11-30 对账): 原档案写的是独立 SeqScanState 结构体与 table_scan_begin/table_scan_end 接口,6.0.0 树实为 ScanState 别名(execnodes.h:1876)加 scan_handler 系列接口;ss_ScanTupleSlot 类型为 TupleTableSlot*(原档案写 HeapTuple);ExecInitSeqScan 真实行号 nodeSeqscan.cpp:1018 起。

**IndexScan节点**:

```cpp
// src/gausskernel/runtime/executor/nodeIndexscan.cpp
// IndexScanState节点数据结构(execnodes.h:1966,真实定义)

typedef struct IndexScanState {
    ScanState   ss;                  // 基础ScanState
    List*       indexqualorig;       // 原始索引条件(供原表达式求值)
    ScanKey     iss_ScanKeys;        // 扫描键
    int         iss_NumScanKeys;
    ScanKey     iss_OrderByKeys;     // 排序键(索引orderBy)
    int         iss_NumOrderByKeys;
    IndexRuntimeKeyInfo* iss_RuntimeKeys;  // 运行时键(执行期才能算出的键)
    int         iss_NumRuntimeKeys;
    bool        iss_RuntimeKeysReady;
    ExprContext* iss_RuntimeContext; // 运行时键求值上下文
    Relation    iss_RelationDesc;    // 索引关系
    IndexScanDesc iss_ScanDesc;      // 索引扫描描述符
    List*       iss_IndexPartitionList; // 分区表索引分区列表
    LOCKMODE    lockMode;
    Relation    iss_CurrentIndexPartition;
} IndexScanState;

// ExecInitIndexScan(nodeIndexscan.cpp:648起,真实流程摘要)
IndexScanState* ExecInitIndexScan(IndexScan* node, EState* estate, int eflags)
{
    IndexScanState* index_state = makeNode(IndexScanState);
    index_state->ss.ps.ExecProcNode = ExecIndexScan;
    ExecAssignExprContext(estate, &index_state->ss.ps);
    // 初始化qual与indexqualorig(ExecInitExprByRecursion或Flatten变体)
    index_state->ss.ss_currentRelation =
        ExecOpenScanRelation(estate, node->scan.scanrelid); // 打开基表
    ExecInitResultTupleSlot(estate, &index_state->ss.ps, tam_ops);
    ExecInitScanTupleSlot(estate, &index_state->ss, tam_ops);
    // 打开索引(index_open, nodeIndexscan.cpp:743)并校验可用性
    index_state->iss_RelationDesc = index_open(node->indexid, lockmode);
    // 创建索引扫描描述符: scan_handler_idx_beginscan
    // (非分区路径 nodeIndexscan.cpp:637,分区路径 :607;
    //  底层签名 genam.h:135: index_beginscan(heapRelation, indexRelation,
    //  snapshot, nkeys, norderbys, scan_state))
    return index_state;
}

// ExecIndexScan(nodeIndexscan.cpp:165) — 真实实现同样委托通用ExecScan:
static TupleTableSlot* ExecIndexScan(PlanState* state)
{
    IndexScanState* node = castNode(IndexScanState, state);
    return ExecScan(&node->ss, (ExecScanAccessMtd)IndexNext, (ExecScanRecheckMtd)IndexRecheck);
}
// IndexNext(nodeIndexscan.cpp:58)内 index_getnext(iss_ScanDesc, 方向)取元组

// ExecEndIndexScan(nodeIndexscan.cpp:439) — 真实流程摘要:
//   ExecClearTuple(结果槽/扫描槽) +
//   scan_handler_idx_endscan(iss_ScanDesc) +
//   index_close(iss_RelationDesc, NoLock) +
//   ExecCloseScanRelation(ss.ss_currentRelation)
```

> 修正说明(2026-11-30 对账): 原档案的 IndexScanState 含 iss_Reversed/iss_KeysOK/iss_NumIndices/iss_Scans 等字段,6.0.0 树实无;索引条件字段名为 indexqualorig(不是 indexqual);索引扫描描述符由 scan_handler_idx_beginscan 创建,ExecEndIndexScan 用 scan_handler_idx_endscan 收尾(原档案写的 index_endscan 只是其底层实现)。

**观察**:

- 扫描节点共用同一个骨架: 循环取元组 → 存入槽 → `ExecQual`过滤 → 命中即返回。
- SeqScan从表扫描描述符取元组,IndexScan从索引扫描描述符取元组,过滤框架完全一致 — 这就是"一次调用返回一个元组"的Volcano流水线约定。
- 每个算子文件都遵循 Init/Exec/End/ReScan 四件套,新增算子只需按此约定接入 `ExecInitNode` 分发表。

> 路径说明: v6.0.0 源码树中执行器实际位于 `src/gausskernel/runtime/executor/`(execMain.cpp、execProcnode.cpp、execUtils.cpp、nodeXxx.cpp均在其中),本节新补内容按实际路径标注。

### 44.2 执行器内存上下文与算子流水线

**三级内存上下文**:

```cpp
// src/gausskernel/runtime/executor/execUtils.cpp:107
// CreateExecutorState函数 (真实源码节选,已对账6.0.0树)

EState* CreateExecutorState()
{
    // 1. 每次执行创建一个查询级上下文"ExecutorState"
    qcontext = AllocSetContextCreate(CurrentMemoryContext,
        "ExecutorState",
        ALLOCSET_DEFAULT_MINSIZE,
        ALLOCSET_DEFAULT_INITSIZE,
        ALLOCSET_DEFAULT_MAXSIZE);

    // 2. EState本体分配在查询级上下文里,随上下文整体释放
    oldcontext = MemoryContextSwitchTo(qcontext);
    estate = makeNode(EState);
    // ...

    // 3. EState持有上下文指针,结束时统一回收
    estate->es_query_cxt = qcontext;
    estate->es_const_query_cxt = qcontext;  // 不会被中途切换的原始查询上下文
    return estate;
}

// src/gausskernel/runtime/executor/execUtils.cpp:271
// CreateExprContext函数 (真实源码节选,已对账6.0.0树)

ExprContext* CreateExprContext(EState* estate)
{
    // ExprContext本体放在查询级上下文
    oldcontext = MemoryContextSwitchTo(estate->es_query_cxt);
    econtext = makeNode(ExprContext);
    // ...

    // 每个ExprContext自带一个"每元组"子上下文
    econtext->ecxt_per_tuple_memory = AllocSetContextCreate(estate->es_query_cxt,
        "ExprContext",
        ALLOCSET_DEFAULT_MINSIZE,
        ALLOCSET_DEFAULT_INITSIZE,
        ALLOCSET_DEFAULT_MAXSIZE);
    // ...
}
```

**每元组内存的重置**:

```cpp
// src/include/executor/executor.h:592
// ResetExprContext宏 (真实源码,已对账6.0.0树)

#define ResetExprContext(econtext) \
    MemoryContextReset((econtext)->ecxt_per_tuple_memory)

// src/gausskernel/runtime/executor/execMain.cpp:2201起
// ExecutePlan函数 (真实源码节选,已对账6.0.0树)

for (;;) {
    // 1. 每取一个元组前,重置每元组上下文
    //    上一元组表达式求值产生的临时Datum在这里整批回收
    ResetPerTupleExprContext(estate);

    // 2. 拉取下一个元组
    slot = ExecProcNode(planstate);
    // ...
}
```

> 修正说明(2026-11-30 对账): 真实代码调用的是 `ResetPerTupleExprContext(estate)` 宏(executor.h:606,内部判 `estate->es_per_tuple_exprcontext` 非空才重置),不是直接 `ResetExprContext(estate->es_per_tuple_exprcontext)`。

**内存层次**:

| 层次 | 上下文 | 生命周期 | 典型内容 |
|------|--------|----------|----------|
| 查询级 | es_query_cxt ("ExecutorState") | 整个查询执行期 | EState、PlanState、ExprContext本体 |
| 节点级 | 各PlanState的工作区子上下文 | 节点生命周期 | 哈希表、排序缓冲等节点工作数据 |
| 每元组级 | ecxt_per_tuple_memory ("ExprContext") | 一个元组处理完即重置 | 表达式求值临时Datum、函数返回的中间结果 |

**算子流水线(Volcano模型)**:

```cpp
// src/include/executor/executor.h:277
// ExecProcNode内联函数 (真实源码节选,已对账6.0.0树)

static inline TupleTableSlot* ExecProcNode(PlanState* node)
{
    // 1. 提前终止检查(如语句被取消)
    if (unlikely(executorEarlyStop())) {
        return NULL;
    }

    // 2. 参数变化时先重扫描(相关子查询/连接内层复用)
    if (node->chgParam != NULL) {
        ExecReScan(node);
    }

    // 3. 函数指针分发到具体算子自己的执行函数
    result = node->ExecProcNode(node);  // 即该节点的ExecSeqScan/ExecNestLoop/...
    return result;
}
```

- 每个算子在Init阶段把自己的执行函数挂到 `node->ExecProcNode`,父算子循环调用子算子,一次传递一个元组 — 计划树"自顶向下驱动、自底向上产数据"就是这么来的。
- `ExecReScan` 是流水线的复位接口: NestLoop每取一个外表元组,就驱动内层节点ReScan一次。
- `ExecProcNodeInstr`(execProcnode.cpp:688)把计时/计数统计包装进同一条流水线,不破坏一次一元组的节奏。

**调优视角**:

- 每元组上下文重置是执行器最重要的内存纪律: 元组级临时分配绝不能跑到查询级上下文,否则内存占用量随处理行数线性膨胀。
- 扫描类节点的CPU开销里,限定条件表达式在每元组上下文中的分配量占比可观 — 把过滤性最强的简单条件放前面,能减少昂贵函数的调用次数。
- EXPLAIN ANALYZE会启用Instrumentation包装路径,本身有开销;对比纯计划形状时用不带ANALYZE的输出。

---

## 总结

- 执行器骨架是四段式: `standard_ExecutorStart`(建EState、初始化节点) → `standard_ExecutorRun` → `ExecutePlan`(循环拉元组) → `standard_ExecutorEnd`(逆序释放),全部在execMain.cpp。
- 三个核心结构: EState是执行期全局状态,TupleTableSlot是元组容器,ExprContext是表达式求值的舞台(扫描元组/内表元组/外表元组三个槽位)。
- `ExecInitNode`按节点标签分发初始化,每类算子一个nodeXxx.cpp,遵循Init/Exec/End/ReScan四件套;新增算子只要接入分发表。
- 扫描算子共用"取元组 → 入槽 → ExecQual → 命中返回"模板,SeqScan与IndexScan只差元组来源。
- 执行器内存分三层: 查询级"ExecutorState"上下文、节点级工作区、每元组"ExprContext"子上下文;`ResetExprContext`每元组重置是内存纪律的核心(executor.h宏定义)。
- `ExecProcNode`以函数指针分发,构成一次一元组的Volcano流水线;`ExecReScan`支撑连接内层复用,`ExecProcNodeInstr`把统计挂上流水线。
- 调优抓手: 元组级临时分配量影响扫描CPU;EXPLAIN ANALYZE自身的Instrumentation开销在精确计时场景要计入。

## 版本注记

- 已逐项源码对账（2026-11-30）：核 17 条，修正 6 处，无未决项。修正清单：① 43.1 三个核心结构为教学简化，补真实定义位置与字段差异（EState execnodes.h:617 / TupleTableSlot tuptable.h:137 / ExprContext execnodes.h:150）；② 43.1 执行流程四段骨架补真实路径与行为差异（InitPlan 内调 ExecInitNode、count 为 long、ExecutePlan 走 DestReceiver、End 走 ExecEndPlan）；③ 43.2 ExecInitNode 返回类型 PlanNode* 改为 PlanState*，T_Gather 分支改为 T_Stream→ExecInitStream；④ 44.1 SeqScan 块：SeqScanState 实为 ScanState 别名，table_scan_begin/table_scan_end 树中不存在，改述 scan_handler/BeginScanRelation 真实链路；⑤ 44.1 IndexScan 块：结构体字段按 execnodes.h:1966 真实定义重写，索引描述符改述 scan_handler_idx_beginscan/idx_endscan；⑥ 44.2 每元组重置改述为 ResetPerTupleExprContext(executor.h:606)。全部修正处均保留修正说明。

- 2026-11-05 断尾补齐,原文 500 行截断。原文截断于44.1节ExecIndexScan代码块内;本次补完该函数与ExecEndIndexScan,并顺势补写44.2执行器内存上下文与算子流水线(三级内存层次/ResetExprContext/函数指针分发)。
- 原文目录中45节(表达式计算与求值)与46节(并行执行机制)未出现在截断前的正文中;46的并行执行在系列09篇(并行执行与执行器调优)展开。
- 源码引用一律为 文件名+函数名,基于 openGauss-server-v6.0.0 源码树逐项核对;未核实处标注⚓待锚。

## 来源

- 源码基线: openGauss-server-v6.0.0 — src/gausskernel/runtime/executor/execMain.cpp:234/579/2201/807(standard_ExecutorStart/standard_ExecutorRun/ExecutePlan/standard_ExecutorEnd)、src/gausskernel/runtime/executor/execProcnode.cpp:494(ExecInitNode)/:688(ExecProcNodeInstr)、src/gausskernel/runtime/executor/execUtils.cpp:107(CreateExecutorState)/:271(CreateExprContext)、src/gausskernel/runtime/executor/execScan.cpp:108(ExecScan)/:34(ExecScanFetch)、src/gausskernel/runtime/executor/nodeSeqscan.cpp:1018(ExecInitSeqScan)/:395(ExecSeqScan)/:252(SeqNext)、src/gausskernel/runtime/executor/nodeIndexscan.cpp:648(ExecInitIndexScan)/:165(ExecIndexScan)/:58(IndexNext)/:439(ExecEndIndexScan)、src/include/nodes/execnodes.h:617(EState)/:677(es_instrument)/:150(ExprContext)/:1876(SeqScanState)/:1966(IndexScanState)、src/include/executor/tuptable.h:137(TupleTableSlot)、src/include/executor/executor.h:277(ExecProcNode内联)/:592(ResetExprContext)/:606(ResetPerTupleExprContext)、src/include/access/genam.h:135(index_beginscan签名)、src/gausskernel/process/stream/execStream.cpp:2223(ExecInitStream)
- 原文 2026-04 学习档案(优化器系列第八部分,500行截断版)
