# Multi-agent 协作：业界模式与实践

| | |
|---|---|
| 状态 | 学习中（公开文档归纳） |
| 日期 | 2026-11-30 |
| 基线 | DSH `zhp@4df3623e0f` |
| 证据 | **二手**：LangChain multi-agent、OpenAI Agents SDK、Claude Agent teams、2025–26 生产向汇总文；本仓对照见 [dsh](./dsh.md) |

> **跳转**见 [05](../05-workspace-conventions.md)。目录 [README](./README.md)。

## 一句话

**生产里多数是 orchestrator–worker，而不是自由 swarm；只有专长／并行／隔离有收益才拆 agent，并写清边界契约、所有权、预算与 Join。**（二手）

---

## 1. 常见拓扑

| 模式 | 控制流 | 适合 | 风险 |
|---|---|---|---|
| **Sequential pipeline** | 固定 A→B→C | 步骤已知可拆 | 僵硬 |
| **Fan-out / fan-in** | 并行再聚合 | 独立子任务 | Join 契约难写清 |
| **Orchestrator–worker** | 主代理动态委派 | 研究／审查／广度（生产最常见） | 成本／延迟随工人数涨 |
| **Supervisor 分层** | 经理管多组 | 大舰队、统一策略 | 层深→漂移与延迟 |
| **Handoff / swarm** | 对等移交控制权 | 开放分流、专家直接对用户说 | 图不可预知→难重试／告警 |
| **Blackboard** | 共享工件空间 | 多源综合 | 争用与版本 |

LangChain 文档另拆：[Subagents（工具式）](https://docs.langchain.com/oss/python/langchain/multi-agent)、Handoffs、Skills（单代理加载专长）、Router、Custom graph。

---

## 2. 产品／框架落点（二手）

| 系统 | 协作模型 |
|---|---|
| **OpenAI Agents SDK** | `Agent.as_tool()`＝经理保持控制；**handoff**＝专家接管本轮；可代码链式／评测环／并行 |
| **LangGraph** | 图节点＝agent；边／状态路由；嵌 subagent／handoff；强 checkpoint／HITL |
| **CrewAI** | Crew＝角色协作；Flow＝更显式流程；经理反复委派易烧钱 |
| **Claude Code** | **Subagents**＝单会话内回报摘要；**Agent teams**（实验）＝多会话＋共享任务＋互发消息 |
| **Anthropic Research 类** | Lead＋隔离上下文子代理再压缩回 Lead |

OpenAI 选用直觉：子任务帮一把但不抢话筒 → as_tool；路由后专家直接说 → handoff。
Claude：只需回报 → subagent；要互商／认领 backlog → teams（token 重，实验）。

---

## 3. 何时才该 multi-agent

反复出现的门槛：

- 有真实 **专长**、**可并行**、**权限／上下文隔离** 收益；
- 否则：单代理＋工具，或**确定性 workflow**。

**不要**仅为「分几个 persona」加 agent——会放大调用次数、handoff、状态机与协调失败面。

---

## 4. 最佳实践摘要

| # | 实践 | 含义 |
|---|---|---|
| 1 | **边界契约** | 跨代理结果：形状锁定、篇幅上限、证据引用；防「小 transcript 回流」 |
| 2 | **所有权清晰** | 谁对用户最终负责、谁持全局态、失败谁处理（Supervisor 保留全局 vs Handoff 移交主权） |
| 3 | **预算** | 深度／宽度／轮次／token／时间硬顶；无进展强制停 |
| 4 | **Join 契约** | 并行：是否等齐、超时部分结论、冲突如何表示 |
| 5 | **可观测** | agent／tool／handoff／延迟／错误全链路 |
| 6 | **可画的图优先** | Swarm 演示好看；生产优先 orchestrator／显式 graph |
| 7 | **高风险人闸** | 贵／不可逆动作前 HITL |

参考向：[LangChain multi-agent](https://docs.langchain.com/oss/python/langchain/multi-agent)、[OpenAI orchestration](https://openai.github.io/openai-agents-python/multi_agent/)、[Claude agent teams](https://code.claude.com/docs/en/agent-teams)、生产模式汇总（如 RockB 2026 topologies、boundary-contract 文）。

---

## 5. 与本仓的桥

本仓默认偏 **orchestrator–worker（tools／activation）**，可选 **共享任务板（agent-team）**；**无一等 handoff 换用户主权**。细节与包地图 → [dsh](./dsh.md)。

## 还没搞懂

1. A2A／MCP 多运行时互操作协议与本仓 subagent 外置 provider 的对齐。
2. 生产 Join 契约的可复用 schema 样例库。
3. Claude teams 与 DSH agent-team 的任务语义逐项 diff（见 dsh 待办）。
