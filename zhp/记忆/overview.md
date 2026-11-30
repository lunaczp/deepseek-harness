# Agent 记忆系统：本仓怎么拆

| | |
|---|---|
| 状态 | 学习中（源码／文档归纳） |
| 日期 | 2026-11-30 |
| 基线 | `zhp@e32ff106bb` |
| 证据 | 源码 + 官方指南；权威见各包 README／`docs/architecture.md`／[mcp-memory](../../docs/user/guide/mcp-memory.zh.md) |

> 证据约定：**实测** = 本机跑过；**源码** = 读仓库确认；**二手** = 外部文档；**推断** = 尚未验证。
> **跳转**见 [05](../05-workspace-conventions.md)。心智 [1000](../1000-harness-mental-model.md)。目录 [README](./README.md)。开源对照 [compare-oss](./compare-oss.md)；LangGraph／Mem0 [langgraph-mem0](./langgraph-mem0.md)；Checkpointer [langgraph-checkpointer](./langgraph-checkpointer.md)。

## 一句话

**本仓没有一等 `MemoryService` 再切长期／短期／全局；记忆是多层叠出来的——权威对话在 Session，工作窗口靠压缩，结构化态靠投影，跨会话事实靠 MCP，人／项目惯例靠指令文件。**（源码归纳）

---

## 1. 设计原则

| # | 原则 | 落点 |
|---|---|---|
| 1 | **model-visible ⟺ logged** | 模型看见的须可从 Session（或显式工具结果）重建 |
| 2 | **权威日志 ≠ 模型窗口** | 日志可很长；每 step 只投影有界 surface；压缩改窗口不删账本 |
| 3 | **跨会话「记住某事实」默认不进内核** | 第三方 **MCP memory**；DSH 不拥有其库／embedding／遗忘策略 |

用 [1000](../1000-harness-mental-model.md) 的话说：**血**管对话真相；压缩／投影是血上的读法；MCP／指令是旁路或注入进血的「外记忆」。

---

## 2. 口语层 → 本仓映射

| 口语 | 本仓落点 | 寿命／范围 |
|---|---|---|
| **工作记忆（短期／上下文窗）** | `deriveMessages()`／Surface；[`compaction`](../16-compaction.md) 摘要 `replace` + 近期尾巴 | 每 step 有界；压窗口，不删日志 |
| **情节／会话记忆** | Session append-only 事件（[12](../12-session-implementation.md)） | 同 Session；resume／fork；跨进程仍在 |
| **结构化会话态** | 投影 fold：goal／todo／plan／cwd…（[长程任务/goal-b](../长程任务/goal-b.md)） | 同 Session；cell 是缓存，权威在日志 |
| **请求／运行时上下文** | `packages/context/*`：time、tmux、harness-dev；`agent.inject`（[14](../14-prompt-assembly.md)） | 注入后常进日志，可压可回放 |
| **项目／用户惯例（半长期）** | `agent-instructions`：`~/.dsh/AGENTS.md`、`~/.agents/`、树内 `AGENTS.md`／`CLAUDE.md` | 跨会话、按 home／cwd；改文件会追加更新消息 |
| **跨会话事实（长期）** | **MCP memory**（Memorix／reference／Engram…） | 跨 Session；存在提供方盘／库 |
| **「全局」Host 态** | settings／credentials／identity／schedule／workspace… | 本机／进程策略；**不是**对话记忆 |
| **进程内缓存** | 打开的 Session、projection cell、goal `activation` | 进程死即丢 |

---

## 3. 分层示意

```text
模型这一步看见的
  ← 工作窗口（surface／压缩后）
  ← 本步注入：runtime context／instructions／@引用／inject

同会话真相（血）
  ← Session 日志（情节）
  ← 投影（goal／todo／…）← fold 同一条日志

跨会话／人偏好
  ← AGENTS 指令链（惯例，进历史消息）
  ← MCP memory 工具（显式记／搜事实）

Host「全局」
  ← settings／凭证／日程／workspace 登记
     （配置与调度，不冒充聊天记忆）
```

---

## 4. 和「长期／短期／全局」教科书对齐

| 教科书说法 | 本仓应理解成 |
|---|---|
| **短期记忆** | 当前模型窗口（压缩后近期对话 + 本步上下文） |
| **长期（会话内）** | 完整 Session 日志 + goal 等投影（窗口看不见时 `get()`／fold 仍在） |
| **长期（跨会话）** | MCP memory（或自建外挂）；**内核无内置知识图谱** |
| **全局记忆** | 易混：拆成 **用户全局指令**（`~/.dsh/AGENTS.md`）／**Host 配置态**／**跨会话 MCP**，勿合成一个包 |

---

## 5. 各层要点（源码家）

### 5.1 工作窗口 = 压缩后的 surface

压力／溢出／`/compact` → 早段收成摘要 user，`replace` 遮罩；原事件仍在日志（[16](../16-compaction.md)）。
**「忘了窗口」≠「丢了账本」。**

### 5.2 情节记忆 = Session

append-only；恢复补账不续跑半截（[06](../06-session-and-resume.md)）。所有 model-visible 输入原则上可重建。

### 5.3 结构化态 = 投影，不是第二套聊天

goal／todo 等：`sessionProjections` + fold；可选 projection-cache 加速（派生缓存）。见 [goal-b](../长程任务/goal-b.md)。

### 5.4 请求上下文组 = 注入进历史的「外设」

[`packages/context/`](../../packages/context/README.zh.md)：默认常挂 `agent-instructions`；time／session-reference／file-reference 等按 profile 启用。约定：**注入以用户角色消息进历史**，故可持久、可压缩。

`agent-instructions` 两条链（[README](../../packages/context/agent-instructions/README.zh.md)）：

- 用户全局：`$DSH_HOME/AGENTS.md` → `$DSH_AGENTS_HOME/AGENTS.md`
- 项目：根→cwd 目录候选 `AGENTS.md`／`CLAUDE.md`（及 local overlay）

### 5.5 跨会话长期 = MCP（产品明确外置）

[mcp-memory.zh.md](../../docs/user/guide/mcp-memory.zh.md)：

- DSH 只挂 MCP 客户端、暴露 `mcp__<server>__<tool>`
- **不**下载服务器、不建其库、不选 embedding、不监管其 HTTP
- 验证套路：会话 A 写入 → **新会话 B** 搜索召回（同 Host 即可）

示例 overlay：`apps/cli/config/examples/mcp-memory/*.cordis.yml`（默认关闭）。

### 5.6 Host 全局 ≠ 记忆子系统

settings／credentials／schedule 任务表等：宿主策略与调度状态；模型可能间接受益（工具／权限），但设计上不要叫「全局记忆模块」。

---

## 6. 取舍（为何这样拆）

| 做法 | 好处 |
|---|---|
| 对话权威只在 Session | resume／审计／压缩／投影同一条链 |
| 压缩只改 surface | 窗口有界；账本可重建投影 |
| 长期事实走 MCP | 可换提供方；不把向量库焊进 loop |
| 指令文件进历史消息 | 可回放、可字节预算、可随 cwd 加深刷新 |
| 无内核 MemoryService | 避免「一个包假装覆盖所有记忆语义」 |

---

## 7. 与长程任务的边界

| | 记忆（本目录） | 长程（[长程任务/](../长程任务/)） |
|---|---|---|
| 问什么 | 模型／系统「还记得什么、从哪读」 | 「还在干什么、谁推进、怎么恢复」 |
| 核心件 | Session／compaction／context／MCP | goal／driver／schedule／jobs／resume |
| 重叠 | goal 投影既是结构化记忆，也是长程目标态 | 压缩既保窗口，也服务长程可跑 |

---

## 还没搞懂

1. session-reference 有界快照与「跨会话记忆」产品语义的边界实测。
2. projection-cache 与「冷启动记忆恢复」时序（hydrate vs 全量 fold）。
3. 与 Claude memdir／Codex memories 配置的逐项对照（可另开篇）。开源产品对照已见 [compare-oss](./compare-oss.md)。
