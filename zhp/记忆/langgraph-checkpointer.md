# LangGraph Checkpointer 实现要点

| | |
|---|---|
| 状态 | 学习中（公开文档／源码 TypedDict） |
| 日期 | 2026-11-30 |
| 基线 | DSH `zhp@43433cfa3c` |
| 证据 | **二手**：[Checkpointers](https://docs.langchain.com/oss/python/langgraph/checkpointers)、[Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)、[checkpoint README](https://github.com/langchain-ai/langgraph/blob/main/libs/checkpoint/README.md)；Checkpoint TypedDict |

> **跳转**见 [05](../05-workspace-conventions.md)。与 Mem0 叠用 [langgraph-mem0](./langgraph-mem0.md)；开源总表 [compare-oss](./compare-oss.md)；本仓 Session [12](../12-session-implementation.md)。

## 一句话

**Checkpointer = 按 `thread_id` 在每个 super-step 边界保存图状态快照；支撑多轮续聊、interrupt、失败恢复、time travel——不是跨用户事实库。**（二手）

---

## 1. 挂载与线程键

```python
graph = builder.compile(checkpointer=InMemorySaver())
graph.invoke(input, {"configurable": {"thread_id": "1"}})
```

- 必须带 `thread_id`，否则无法存／resume。
- 可选 `checkpoint_id`：从某一历史快照续／重放。
- **复用 `thread_id` ≠ 自动「接着上次节点跑」**——还看有无新 input、是否未完成、是否指定 checkpoint。

---

## 2. 核心名词

| 概念 | 含义 |
|---|---|
| **Thread** | 一条执行线；主键 `thread_id`；挂一串 checkpoint |
| **Super-step** | 图的一拍：本拍调度节点（可并行）跑完 → 再打完整快照 |
| **Checkpoint** | 某一时刻状态快照（channel 值＋版本＋versions_seen） |
| **Pending writes** | 同拍已成功节点的写出；另节点失败也不丢，resume 不重跑成功节点 |
| **checkpoint_ns** | 根图 `""`；子图 `node:uuid`，嵌套用 `\|` |

顺序 `START→A→B→END`：输入、A、B 等各有边界；文档例约 4 个 checkpoint。Time travel **只能**落在完整 checkpoint（super-step 边界），不是任意语句中间。

---

## 3. Checkpoint 数据结构（实现层）

源码 TypedDict 要点：

| 字段 | 作用 |
|---|---|
| `v` / `id` / `ts` | 格式版本；单调递增 id；ISO 时间 |
| `channel_values` | 各 channel（≈ state 字段）当前值 |
| `channel_versions` | 每 channel 单调版本 |
| `versions_seen` | **每节点**已消费的 channel 版本 → 调度下一拍 |
| `updated_channels` | 本拍更新过的 channel |

对外常用 `StateSnapshot`：`values`、`next`、`config`（含 `checkpoint_id`）、`metadata`（`source`／`writes`／`step`）、`parent_config`、`tasks`。

State 字段常带 **reducer**（如 `Annotated[list, add]`）：新输入／写出是 **合并**，不是整表覆盖。同一 thread 再 `invoke` 新消息 = 叠状态；要空状态 → 新 `thread_id`。

---

## 4. 运行时读写逻辑

```text
invoke(config 带 thread_id)
  → load 最新（或指定）checkpoint
  → reducer 合入本次 input（若有）
  → 按 versions_seen／边 调度本拍节点
  → 节点完成 → put_writes（pending）
  → 本拍成功 → put 完整 checkpoint
  → interrupt／失败 → 停在边界；再 invoke 续
```

| 目的 | 调用 |
|---|---|
| 新用户输入 | `invoke(input, config)` |
| 出错后续跑 | `invoke(None, config)` |
| 回答 interrupt | `invoke(Command(resume=…), config)` |
| 时光机重放 | `invoke(None, snapshot.config)`（来自 `get_state_history`） |

API：`get_state`／`get_state_history`／`update_state`（人工改后再 fork）。

---

## 5. Saver 后端

实现 `BaseCheckpointSaver`：`get_tuple`／`list`／`put`／`put_writes`／`delete_thread`（及 `a*`）。

| 实现 | 场景 |
|---|---|
| `InMemorySaver`／`MemorySaver` | 测／演示；**进程重启全丢** |
| `SqliteSaver` | 本地小项目 |
| `PostgresSaver`／`AsyncPostgresSaver` | 生产；先 `setup()` |

- 序列化默认 `JsonPlusSerializer`；可套 `EncryptedSerializer`。
- Postgres：`thread_id` 宜 &lt;255 字符。
- 长对话 checkpoint **会涨**：需保留／清理策略。

---

## 6. 与「模型窗口」分离

Checkpointer 存的是 **图 state 全貌**。
进 LLM 的窗口仍由节点 trim／summarize／取最近 N——**有 checkpointer ≠ 每次全历史进模型**。

---

## 7. 与 DSH Session 对照

| LangGraph Checkpointer | DSH |
|---|---|
| `thread_id` 上 checkpoint 链 | Session 事件日志 |
| Super-step 边界快照 | turn／step 边界（语义不完全同一） |
| Pending writes | 工具结果落日志；崩溃补账密封 |
| Reducer 合并新输入 | append-only + 投影 fold |
| 不负责跨用户事实 | 同：跨会话靠 Store／MCP |

差异：LangGraph 偏 **可变 state 的版本化快照**；DSH 偏 **append-only 事件溯源**。目标都是可恢复的短程会话态。

---

## 8. 易混点

1. Checkpointer ≠ Mem0／Store（thread 执行态 vs 跨 thread 事实）。
2. 子图自有 `checkpoint_ns`；跨图共享常用 Store。
3. 最新 checkpoint 已无未完成工作时，resume 可能直接返回结果、不再跑节点。

## 还没搞懂

1. `checkpoint_writes` 与 Postgres 表结构的逐列对照。
2. 子图与父图 state 可见性边界的完整规则。
3. 与 DSH interruptedTurnClosers 的故障语义逐条 diff。
