# 本仓 Multi-agent：subagent／team／workflow

| | |
|---|---|
| 状态 | 学习中（源码／既有 zhp） |
| 日期 | 2026-11-30 |
| 基线 | `zhp@4df3623e0f` |
| 证据 | 源码；权威见 [subagent 子系统](../../docs/subsystems/subagent.zh.md)、[agent-team](../../docs/subsystems/agent-team.zh.md)；笔记 [29](../29-subagent.md)、[28](../28-workflow.md) |

> 业界模式见 [overview](./overview.md)。目录 [README](./README.md)。

## 一句话

**DSH 无单一 MultiAgentRuntime 产品名；协作＝`ctx.subagents` 委派树 ＋ 可选 `agent-team` 共享任务板 ＋ workflow 扇出；默认 orchestrator–worker，非 handoff 换主权。**（源码）

---

## 1. 分层示意

```text
父 Agent（orchestrator）
  ├─ tool-subagent / fork     → ctx.subagents.startActivation
  │     spawn＝新上下文；fork＝带父已完成前缀
  │     delivery: parent（inbox 通知）| caller（workflow await）
  ├─ tool-subagent-control    → send_message / interrupt / list / wait
  ├─ agent-team（可选）       → 同树共享任务 DAG（claim／依赖／CAS）
  ├─ workflow.agent()         → 脚本扇出，常 caller 收结果
  └─ scope / Session / 权限   → 子不继承 scope；各有 Session
```

jobs＝后台进程，**不是** peer agent（[18](../18-jobs.md)）。goal＝会话目标态，可与委派并存，不替代编排（[长程任务/goal](../长程任务/goal.md)）。

---

## 2. 与业界模式对照

| 本仓能力 | 业界对应 | 要点 |
|---|---|---|
| **`ctx.subagents`** | Orchestrator–worker；agents-as-tools | Provider：spawn／fork／acp／codex／claude…；工具立即返回 `name`，父靠 **settled** 通知看结果（[29](../29-subagent.md)） |
| **send_message／wait／interrupt** | 树内消息／汇合／取消 | 控制面在 subagent；任务变更**不**自动结束 wait／塞 inbox |
| **`dsh-agent-team`** | 共享任务板 ≈ Claude teams task list 轻量版 | 叠在**已有** subagent 树上；同检出；任务 CAS、依赖 DAG、`writeScopes` 仅警告不锁；默认**关** |
| **workflow `agent()`** | 代码编排／fan-out | 常 `delivery: 'caller'`，脚本聚合（[28](../28-workflow.md)） |
| **Handoff 换用户主权** | OpenAI handoff／swarm | **非**一等；续聊用 send_message，父仍是树根 |

### 刻意弱／不做

- 默认不开 peer swarm 互抢全局态。
- 进程外 provider 多 one-shot、弱续聊。
- Team **不**隔离 worktree、不跨进程协调、不自动释放 owner（[agent-team README](../../packages/team/agent-team/README.zh.md)）。

相对 Claude：**subagent ≈ 单会话委派回报**；**agent-team ≈ 可选共享任务板**（绑同一棵 DSH 树，不是多独立 CLI 舰队）。

---

## 3. Subagent 要点（家在 [29](../29-subagent.md)）

| | |
|---|---|
| Seam | Definition `ctx.subagents`；Provider register；Consumer 工具／workflow |
| 入口 | `startActivation`：`prepareContinuable` → local，否则 external |
| delivery | `parent`＝结算进父 inbox＋catalog；`caller`＝只兑现 `activation.result` |
| 模型工具 | `subagent`／`subagent_fork` **立即**返回 name；control：`send_message`／`interrupt_agent`／`list_agents`／`wait_agent` |
| 深度／目录 | `maxDepth`；cwd 相对父或捕获父 cwd；**scope 不向下继承**（[23](../23-scope.md)） |

调用链示意：

```text
模型 subagent(...) → startActivation(delivery:parent) → 返回 name
  → 子跑 loop → notifySettlement → 父 inbox（subagent-settled）
```

---

## 4. Agent Team 要点

| | |
|---|---|
| 何时用 | 需持久共享任务归属／依赖；否则普通 subagent 够 |
| 开关 | 根 Session「使用智能体团队」／`team/mode`；`defaultEnabled` 可选；恢复不套默认 |
| 成员 | 根＋可继续后代；`list_agents`／`send_message` 发现与联系 |
| 任务板 | 添加／claim／完成／释放／重开；依赖就绪才可 claim；revision CAS |
| 文件提示 | `writeScopes` 重叠只警告，不阻塞 |
| 等待 | 仍用标准 `wait_agent`；**任务变化不唤醒** wait——需显式 `send_message` |

类型与投影：[agent-team.zh.md](../../docs/subsystems/agent-team.zh.md)。

---

## 5. 实践清单 ↔ 本仓

| 业界实践 | DSH |
|---|---|
| 先问要不要 multi-agent | 无 team 时普通 subagent 即够 |
| Orchestrator 保留最终回答 | 默认 parent 收 settled |
| 边界／篇幅 | `outputSchema`、子 Session 隔离；契约靠 prompt／工具设计 |
| 深度预算 | `maxDepth`；team `maxTasks` |
| 可观测 | Session 事件、`subagent/start\|end`、catalog／Web 投影 |
| 并行 Join | `wait_agent`／workflow await／任务依赖；**无**统一 Join 产品框架 |
| Handoff 换主权 | 非一等 |

### 选用直觉

| 需求 | 倾向 |
|---|---|
| 侧路调研、别脏主上下文 | `subagent`／`subagent_fork` |
| 多工人认领共享 backlog | 开 **agent-team** |
| 确定性多步编排 | **workflow**（或外挂 LangGraph） |
| 专家直接对用户说完 | 他系 handoff／Claude teams；本仓需自建产品语义 |
| 仅并行 bash | **jobs** |

---

## 还没搞懂

1. fork 种子与 compaction 边界（[29](../29-subagent.md) 待办）。
2. cold resume／跨进程 continuation 限制。
3. Claude Agent teams 与 DSH agent-team 任务／消息语义逐项 diff。
4. Join 契约若产品化，应落在 team、workflow 还是新 seam。
