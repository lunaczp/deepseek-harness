# LangGraph 记忆原语与 Mem0（详解＋是否结合）

| | |
|---|---|
| 状态 | 学习中（公开文档） |
| 日期 | 2026-11-30 |
| 基线 | DSH `zhp@43433cfa3c` |
| 证据 | **二手**：LangGraph [memory](https://docs.langchain.com/oss/python/concepts/memory)／[add-memory](https://docs.langchain.com/oss/python/langgraph/add-memory)；Mem0 [how-it-works](https://docs.mem0.ai/core-concepts/how-it-works)、[LangGraph 集成](https://docs.mem0.ai/integrations/langgraph) |

> Checkpointer 实现专篇：[langgraph-checkpointer](./langgraph-checkpointer.md)。开源总表 [compare-oss](./compare-oss.md)。本仓 [overview](./overview.md)。

## 一句话

**LangGraph 提供 Checkpointer（线程态）＋哑 Store（跨线程 KV）；Mem0 是带抽取／检索政策的记忆服务。二者常结合：前者管图续跑，后者管跨会话事实——不要抢同一长期职责。**（二手）

---

## 1. 差在哪

| | **LangGraph** | **Mem0** |
|---|---|---|
| 是什么 | 编排框架的持久化**原语** | 记忆**产品／服务**（可挂任意 agent） |
| 默认记什么 | 短期：整段 thread **图 state**；长期：你 `put` 的 JSON | 默认 **抽取事实句**，非全文 transcript（`infer=False` 可存原文） |
| 政策谁定 | **你**（框架不猜「该记啥」） | **抽取 LLM + add／search** |

LangGraph ≈ 状态／KV 存盘插槽；Mem0 ≈ 跨会话事实中间件。

---

## 2. LangGraph 两层

### 2.1 短期 = Checkpointer

见 [langgraph-checkpointer](./langgraph-checkpointer.md)。要点：`thread_id`、super-step 快照、HITL／恢复／time travel；**存盘 ≠ 全塞进模型**。

### 2.2 长期 = Store

- `BaseStore`：`(namespace…, key) → JSON`；常带 `user_id`。
- **不**每轮自动写；节点显式 `search`／`put`。
- 可挂 embedding 做语义 search。

概念上可实现（非内置三库）：

| 类型 | Agent 例子 |
|---|---|
| Semantic | 用户事实：单一 profile JSON **或** document collection |
| Episodic | few-shot 轨迹 |
| Procedural | reflection 改 system prompt |

写入时机：**hot path**（对话中决定记）vs **background**（结束后巩固）。

---

## 3. Mem0 两拍

1. 有价值交互后 **`add`**（抽取 → 去重／嵌入 → 实体）
2. 下次模型调用前 **`search`**，**应用**决定塞进 prompt 哪些

默认存记忆句非 transcript。自动路径偏 **additive**（搬家可能并排新旧事实，除非显式 update／delete）。

| 作用域 | 典型 id |
|---|---|
| Conversation 过程态 | 应用自管，Mem0 不管 |
| Session | `run_id` |
| User | `user_id` |
| Org | 产品层共享 |

存储：SQL（事实权威）＋ Vector＋ Entity；**Graph Memory 多在 Platform**，OSS 能力看 fine print。

---

## 4. 一般结合用吗？

**会，而且常见**——分两件事：

```text
LangGraph
  ├─ Checkpointer + thread_id  → 本线程续跑／HITL／崩溃恢复
  └─ 节点：Mem0 search → LLM → Mem0 add  → 跨线程用户事实
```

官方集成示例：[docs.mem0.ai/integrations/langgraph](https://docs.mem0.ai/integrations/langgraph)。

| 层 | Owner |
|---|---|
| 短期线程态 | **Checkpointer** |
| 跨会话事实 | **Mem0**（或只用 LangGraph **Store**，二选一） |

**不要：** Mem0 与 Store 抢同一长期职责（双写）；用 Mem0 代替 Checkpointer（Mem0 不存图 state／interrupt）。

Buy vs build：要抽取／检索开箱 → Mem0；要自管 schema → Store。

---

## 5. 映射本仓

| 组合 | DSH 类比 |
|---|---|
| Checkpointer | Session／resume |
| 节点 trim／summarize | compaction／surface |
| Mem0 或 Store | MCP memory／自建长期存储 |

DSH 路线：Session 权威 + 外挂跨会话；不把 Mem0 焊进内核。

## 还没搞懂

1. LangMem 与 Mem0 在 LangGraph 上的重叠实测。
2. Mem0 OSS vs Platform 同任务差。
3. hot path `add` 延迟对 coding agent 体验的影响。
