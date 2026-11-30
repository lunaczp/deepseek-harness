# 长程对照：DSH vs Claude Code hooks vs Codex thread／goal／hooks

| | |
|---|---|
| 状态 | 学习中（公开文档 + 本地双仓源码） |
| 日期 | 2026-11-30 |
| 基线 | DSH `zhp@694ca8d9b8`；Codex `/Users/lux/Github/openai/codex`；Claude `/Users/lux/Github/lunaczp/claude-code-leak` |
| 证据 | DSH＝源码／本目录；Claude＝hooks 文档 + leak 仓 commands；Codex＝hooks 文档 + **本地 goal 源码**；总对照 [zhp-claude](../../zhp-claude/dsh-vs-claude-code.md)、[zhp-codex](../../zhp-codex/dsh-vs-codex.md) |

> **跳转**见 [05](../05-workspace-conventions.md)。本目录 [README](./README.md)；DSH Goal [goal](./goal.md)；**Codex Goal 专篇** [codex-goal](./codex-goal.md)；总览 [overview](./overview.md)。

## 一句话

**DSH 与 Codex 都有一等「会话级 goal」状态机；Claude Code 没有对等 `/goal`。三系的「别停」还可叠加 lifecycle hooks（Stop／asyncRewake）；Codex 会话单元产品名是 thread。**（源码＋文档）

---

## 1. 先对齐名词

| 概念 | DSH | Claude Code | Codex |
|---|---|---|---|
| 对话／账本单元 | **Session**（事件日志） | session + transcript JSON | **Thread**（rollout／transcript + 元数据） |
| 再打开 | resume／补账密封 | resume → `SessionStart` | `codex resume`／SDK `thread_resume`；`SessionStart` `source=resume` |
| **一等 goal** | **`ctx.goals`**（`goal/change`） | **无**（见下） | **`Feature::Goals`**：`/goal` + `ext/goal` + goals SQLite → [codex-goal](./codex-goal.md) |
| 「别停，再干」 | `goal-round-driver`（idle＋armed）或人／schedule | **`Stop`**／`asyncRewake`；proactive／Auto tick | goal **runtime** 续跑；另加 **`Stop`** hooks／`exec queue` |
| 后台叫醒 | jobs／schedule；activation | asyncRewake；session_crons | async hook 默认不自开 turn；goal idle 续跑 |
| 扩展点形态 | Cordis `ctx.on`／`effect`／seam | settings／plugin **hooks** | hooks（须信任）+ Rust **ext**（含 goal） |

Harness 总貌仍见 [zhp-claude](../../zhp-claude/dsh-vs-claude-code.md)、[zhp-codex](../../zhp-codex/dsh-vs-codex.md)。

**Claude 近亲（不是 goal）：** `/plan`、`/tasks`（后台任务）、`TodoWrite`、proactive／Auto——清单／计划／自驱循环，无 ThreadGoal 式 objective＋status 一等类型（leak 仓 `src/commands/` 无 `goal` 命令）。

---

## 2. 四层问题怎么接

对照 [overview](./overview.md) §1：

| 层 | DSH | Claude Code | Codex |
|---|---|---|---|
| **目标** | `goal/change`；fold | 无一等；靠 plan／todo／prompt | **ThreadGoal**（SQLite＋rollout 事件） |
| **编排** | driver／schedule／人；状态≠调度（activation 另轴） | Stop／asyncRewake／proactive | GoalRuntime 续跑＋预算；Stop hooks；`exec queue` |
| **上下文** | compaction + surface；goal fold 不靠窗口 | compact；`PreCompact` | Pre／PostCompact；goal continuation 模板强调 worktree 证据 |
| **执行** | jobs／subagent／workflow | 后台 Bash；Task／swarm | async hooks；subagent／guardian |
| **恢复** | 补账；activation 默认 disarm | transcript + SessionStart | thread resume／fork；paused goal 可提示再开；`restore_thread_runtime_after_resume` |

---

## 3. Goal：DSH ↔ Codex（Claude 缺席）

| | DSH | Codex | Claude |
|---|---|---|---|
| 有无 | 有 | 有（feature 门） | **无**对等 `/goal` |
| 入口 | `/goal`、tool-goal | `/goal …`、create／get／update_goal | `/plan`、`/tasks`、TodoWrite… |
| 权威存储 | Session 事件 | **goals SQLite** + `ThreadGoalUpdated` | — |
| 上限 | maxRounds | token_budget／usage | — |
| 续跑 | 可选 driver＋armed | GoalRuntime＋continuation 模板 | Stop／proactive 外挂式 |

细节专篇：[codex-goal](./codex-goal.md)；DSH：[goal](./goal.md)／[goal-b](./goal-b.md)／[goal-c](./goal-c.md)。

---

## 4. Hooks：仍是「续跑扳手」，不是 goal 替代品

### 4.1 Claude Code（文档）

- **Stop**：exit 2／`decision:block` → 阻止停轮。
- **`asyncRewake`**：后台结束 exit 2 → system reminder 叫醒。
- 不定义 objective／phase 账本。

### 4.2 Codex（文档＋源码）

- Stop 续跑与 Claude 近亲（`decision:block`＋`reason` 当续跑 prompt；`stop_hook_active`）。
- **与内置 Goal 并存**：hooks 是通用生命周期；Goal 是 thread 领域状态＋runtime。不要把「只有 hooks」当成 Codex 长程全貌。

### 4.3 和领域 goal 的差别

| | Stop hooks | DSH／Codex goal |
|---|---|---|
| 权威「目标还在吗」 | 通常不在 hook 协议里 | 在（Session 事件或 goals DB） |
| 谁决定再开一轮 | 脚本 exit／JSON | driver／GoalRuntime／人 |
| 上限 | 脚本自管或易连环 | rounds／token budget／phase |
| 形态 | 用户配置 shell／MCP | 一等产品／扩展 |

**hooks = 拦截器；goal = 领域账本（DSH／Codex 有，Claude 无）。**

---

## 5. Thread（Codex）vs Session（DSH）

| | Codex **thread** | DSH **Session** |
|---|---|---|
| 产品说法 | resume／fork／queue 带 thread id | Session 日志 + agent 绑定 |
| 长程 | 对话身份 + **可叠 ThreadGoal** | 对话身份 + **可叠 ctx.goals** |
| 外控推进 | `codex exec queue --thread …` | followup／schedule／driver |

**Thread／Session = 对话身份；Goal = 完成目标状态机。** 两者正交叠用。

---

## 6. 对照速查

| 设计问题 | Claude | Codex | DSH |
|---|---|---|---|
| 有没有 `/goal`？ | 无 | **有**（Goals feature） | **有** |
| 模型停了怎么接着干？ | Stop／asyncRewake／proactive | GoalRuntime＋Stop／queue | driver＋armed／schedule |
| 「目标」存在哪？ | 无一等 | goals DB＋rollout | `goal/change` |
| 防死循环 | hook 自管 | token／usage 状态＋人 pause | maxRounds／disarm／审批 |
| 进程挂了？ | resume session | resume thread；goal runtime restore／提示 | 补账；fold；默认 disarm |

---

## 7. 互学（推断）

| 可学 | 内容 |
|---|---|
| Codex → DSH | token 预算闸、continuation 审计文案、resume 时对 paused goal 的显式提示 |
| DSH → Codex | activation 与持久 phase 分离、续跑权不随崩溃默继、model-visible ⟺ logged |
| Claude | Stop／asyncRewake 外挂续力；plan／tasks 另一路产品抽象 |

---

## 还没搞懂

1. Claude Task／TeammateIdle 与 DSH／Codex goal 的事件级映射。
2. Codex goal continuation 与 Stop hook 同时触发时的仲裁。
3. 三系同任务跑一遍的 transcript／jsonl 对照。
