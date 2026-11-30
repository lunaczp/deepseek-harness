# 开源 Agent 记忆实现对照（相对本仓）

| | |
|---|---|
| 状态 | 学习中（公开文档归纳） |
| 日期 | 2026-11-30 |
| 基线 | DSH `zhp@f2dedc69d9` |
| 证据 | **二手**（各官方文档与 2026 汇总文）；本机未跑基准。权威链接见各节。 |

> **跳转**见 [05](../05-workspace-conventions.md)。本仓分层 [overview](./overview.md)；MCP 外置 [mcp-memory](../../docs/user/guide/mcp-memory.zh.md)。

## 一句话

**开源「记忆」常见三类：外挂服务（Mem0）、运行时自管分页（Letta）、harness 账本＋文件／MCP（OpenHands／DSH）。DSH 属第三类；跨会话事实不进内核。**（二手归纳）

---

## 1. 三类哲学

| 型 | 代表 | 要点 |
|---|---|---|
| **A. 服务型** | [Mem0](https://docs.mem0.ai/) | 与 loop 解耦；轮前 `search`、轮后 `add`；LLM 抽取事实 |
| **B. 运行时型** | [Letta](https://docs.letta.com/)／MemGPT | 记忆工具焊进控制流；agent 自改 core／搜 archival（OS 分页隐喻） |
| **C. Harness 账本型** | [OpenHands](https://docs.openhands.dev/)、DSH；[LangGraph](https://docs.langchain.com/oss/python/langgraph/add-memory) checkpoint | 权威在事件／线程状态；窗口靠 trim／summary／compaction；长期另挂文件／Store／MCP |

---

## 2. 对照表

| 项目 | 定位 | 短期／会话 | 长期／跨会话 | 谁决定记什么 | 对 DSH |
|---|---|---|---|---|---|
| **LangGraph** | 编排原语 | **Checkpointer**（`thread_id` 图状态） | **Store**（跨 thread namespace KV；不自动写） | 应用显式 `put`／`search`（或 LangMem） | Session≈checkpoint；MCP／自建 store≈长期 |
| **Mem0** | 记忆服务 | `run_id`；对话原文多半应用自管 | `user_id`／org；向量＋历史 SQL；ADD／UPDATE／DELETE | 抽取流水线 | ≈ 官方 **MCP memory** 角色，非 Session 替代 |
| **Letta／MemGPT** | Agent 运行时 | 指令＋**core blocks**＋消息队列；溢出警告／flush | archival／**MemFS** | 模型工具自管 | 更像换整套 runtime；难当一插插件 |
| **OpenHands** | coding agent | 事件流＋**condenser**；可 disk persist | 可选 **MEMORY.md** 用户／项目两档 | Agent 维护 Markdown；索引有字符预算 | 最像：账本＋压缩；长期≈指令／文件 |
| **Graphiti**（Zep OSS 轴） | 时序知识图谱框架 | episode 摄入 | 实体／边＋`valid_at`；混合检索 | 摄入管道建图 | ≈ 高级外置图谱／MCP；Zep CE 已停更 |
| **MCP Reference Memory 等** | 工具协议后端 | — | JSONL／图谱工具 | 模型 write／search | **DSH 文档化外置路径** |

文档入口（二手）：

- LangGraph memory：[concepts/memory](https://docs.langchain.com/oss/python/concepts/memory)、[add-memory](https://docs.langchain.com/oss/python/langgraph/add-memory)
- Mem0：[how-it-works](https://docs.mem0.ai/core-concepts/how-it-works)、[OSS overview](https://docs.mem0.ai/open-source/overview)
- Letta：[memory blocks](https://docs.letta.com/v1-sdk/memory/memory-blocks)、[archival](https://docs.letta.com/v1-sdk/memory/archival-memory)；MemGPT 论文 [arXiv](https://arxiv.org/html/2310.08560)
- OpenHands：[persistent-memory](https://docs.openhands.dev/sdk/guides/persistent-memory)、[convo-persistence](https://docs.openhands.dev/sdk/guides/convo-persistence)
- Graphiti：[getzep/graphiti](https://github.com/getzep/graphiti)

---

## 3. 分层细节（二手摘要）

### 3.1 LangGraph

- **短期**＝线程内 state，靠 checkpointer 持久／恢复／time-travel。
- **长期**＝`BaseStore`；compile 时注入，节点内显式读写。
- 刻意不把「什么值得记」产品化进框架（与旧 ConversationBufferMemory 分手）。
- 窗口爆：trim／删消息／summarize——应用策略，非单一 Memory 产品。
- 详解／与 Mem0 叠用：[langgraph-mem0](./langgraph-mem0.md)；Checkpointer 实现：[langgraph-checkpointer](./langgraph-checkpointer.md)。

### 3.2 Mem0

- 层：conversation（应用）／session（`run_id`）／user／org。
- 写：抽取 → 去重／嵌入 →（平台）实体／图。
- 读：语义＋关键词等融合后由应用塞进 prompt。
- OSS 默认常 Qdrant＋SQLite；**图记忆等能力可能仅 Platform**——选型要读 fine print。
- 与 LangGraph 结合：Checkpointer 管线程态，Mem0 管跨会话事实（见 [langgraph-mem0](./langgraph-mem0.md) §4）。

### 3.3 Letta／MemGPT

- 主上下文 ≈ RAM：系统指令、可写 working／blocks、FIFO 消息。
- 外存 ≈ disk：recall／archival；靠工具搬入主上下文。
- 压力警告 → 模型决定写入 core／archival → flush 摘要。
- 适合「长期数字同事」；**采用成本＝换 runtime**。

### 3.4 OpenHands

- 会话：event stream → ConversationMemory → LLM messages；condenser 摘要忘记的事件。
- 跨会话（opt-in）：`~/.openhands/memory/` 与 `.openhands/memory/` 的 `MEMORY.md`（＋日日志按需读）；注入带不可信标记与字符预算。
- AGENTS.md＝指令；MEMORY.md＝学到的事实——与 DSH「指令链 vs MCP」分工同构，形态是文件而非向量。

### 3.5 Graphiti／Zep

- Graphiti：时序 context graph（episode／实体／边／有效期）。
- Zep 商业层建在其上；社区 Edition 已停更，OSS 重心在 Graphiti。

---

## 4. 映射回本仓 [overview](./overview.md)

| DSH 层 | 开源常见对应 |
|---|---|
| Surface／compaction | OpenHands condenser；LangGraph trim／summarize；MemGPT queue flush |
| Session 日志 | LangGraph checkpoint；OpenHands events；Letta 消息／recall |
| Goal／投影 | 多半另做；Mem0／Letta **不**替代 goal 状态机 |
| AGENTS 指令 | OpenHands AGENTS＋可选 MEMORY.md；Letta persona／blocks |
| MCP memory | Mem0／Graphiti／reference memory 的插入点 |

**本仓刻意不做** Mem0／Letta 式内核抽取／自管分页 → 账本单一、可审计、记忆提供方可换（见 [mcp-memory](../../docs/user/guide/mcp-memory.zh.md)）。

---

## 5. 选用直觉

| 你要… | 更贴 |
|---|---|
| 给现有 coding harness 加跨会话偏好 | Mem0 或 **MCP memory（DSH 已文档化）** |
| 长期数字同事、自改人设 | Letta |
| 图编排＋自定记什么 | LangGraph checkpointer + store（±LangMem） |
| 仓库可 commit 的项目记忆 | OpenHands MEMORY.md／AGENTS 路线 |
| 事实随时间失效 | Graphiti |

---

## 还没搞懂

1. Claude memdir／Codex memories 与 OpenHands MEMORY.md 的逐项对照（overview 待办）。
2. Mem0 OSS vs Platform 在同一任务上的能力差实测。
3. Graphiti MCP server 与 DSH `mcp-memory` overlay 联调路径。
