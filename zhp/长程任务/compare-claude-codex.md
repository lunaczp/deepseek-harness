# 长程对照：DSH vs Claude Code hooks vs Codex thread／hooks

| | |
|---|---|
| 状态 | 学习中（公开文档 + 既有双仓对照） |
| 日期 | 2026-11-30 |
| 基线 | DSH `zhp@c3caf8eaa8`；Claude／Codex 以官方 hooks／CLI 文档为准 |
| 证据 | DSH＝源码／本目录；Claude＝[Hooks reference](https://code.claude.com/docs/en/hooks)；Codex＝[Hooks](https://learn.chatgpt.com/docs/hooks)、[Developer commands](https://learn.chatgpt.com/docs/developer-commands.md)；总对照 [zhp-claude](../../zhp-claude/dsh-vs-claude-code.md)、[zhp-codex](../../zhp-codex/dsh-vs-codex.md) |

> **跳转**见 [05](../05-workspace-conventions.md)。本目录 [README](./README.md)；Goal 系列 [goal](./goal.md)；总览 [overview](./overview.md)。

## 一句话

**DSH 把「还在干什么」做成会话内领域状态机（goal）再可选 driver 续跑；Claude／Codex 的长程续力主要靠生命周期 hooks（尤其 Stop）和外挂脚本，会话单元在 Codex 侧产品名是 thread。**（文档＋源码归纳）

---

## 1. 先对齐名词

| 概念 | DSH | Claude Code | Codex |
|---|---|---|---|
| 对话／账本单元 | **Session**（事件日志） | session + transcript JSON | **Thread**（rollout／transcript + 元数据） |
| 再打开 | resume／补账密封 | resume → `SessionStart` | `codex resume`／SDK `thread_resume`；`SessionStart` `source=resume` |
| 「别停，再干」 | `goal-round-driver`（idle＋armed）或人／schedule | **`Stop`**：exit 2 或 `decision:block` → 续对话 | **`Stop`**：`decision:block`＋`reason` 当续跑 user prompt；或 exit 2 |
| 后台叫醒 | jobs 通知／schedule；activation | **`asyncRewake`** Stop：后台挂起，exit 2 再 wake | 后台 `async` hook：**不**自开新 turn；续跑靠同步 Stop |
| 目标状态机 | **`ctx.goals`**（phase／rounds／revision） | **无**一等 goal 包；靠 prompt／Task／外挂约定 | **无**一等 goal；靠 Stop／外挂／记忆脚本 |
| 扩展点形态 | Cordis `ctx.on`／`effect`／seam | settings／plugin **hooks**（命令／HTTP／MCP…） | `hooks.json`／config **hooks**（须信任） |

Harness 总貌仍见 [zhp-claude](../../zhp-claude/dsh-vs-claude-code.md)、[zhp-codex](../../zhp-codex/dsh-vs-codex.md)；本文只切**长程**。

---

## 2. 四层问题怎么接

对照 [overview](./overview.md) §1：

| 层 | DSH | Claude Code | Codex |
|---|---|---|---|
| **目标** | `goal/change` 权威；fold 可读 | 聊天／AGENTS／外挂状态文件；hooks 不定义 phase | 同左；thread 历史可很长但不等于 objective 状态机 |
| **编排** | driver／schedule／人；**状态≠调度** | Stop 拦截停轮；`asyncRewake`；`session_crons`（Stop 输入里可见） | Stop 续跑；`codex exec queue [--resume]` 往 thread 塞消息 |
| **上下文** | compaction + surface；goal fold 不靠窗口 | compact；`PreCompact` 等 | `PreCompact`／`PostCompact`；compact 后可再跑 `SessionStart` matcher=`compact` |
| **执行** | `jobs`／subagent／workflow | 工具内后台进程；async／asyncRewake hooks | async hooks；subagent 起停事件 |
| **恢复** | 补账不续跑半截；activation 默认 disarm | transcript + SessionStart；Stop 不保证崩溃语义 | thread resume／fork；Interrupt hook **不能**阻止打断或重启 turn |

---

## 3. Hooks：两边的「续跑扳手」

### 3.1 Claude Code（文档）

- 节奏：会话级 `SessionStart`／`SessionEnd`；轮级 `UserPromptSubmit`／`Stop`／`StopFailure`；工具级 Pre／PostToolUse…
- **Stop**：模型「说完要停」时；exit **2**（或 `decision:"block"`）→ **阻止停下来、继续对话**；`reason`／stderr 回灌模型。
- **`asyncRewake: true`**：Stop 上后台跑；进程 exit 2 → 用 stderr／stdout 当 system reminder **叫醒** Claude（适合长挂起后回来）。
- 风险（公开 issue／实践）：失败的 asyncRewake 可能造成反复 wake；钩子是**外挂策略**，不是仓内 goal 上限。

### 3.2 Codex（文档）

- 事件集与 Claude **近亲**（PreToolUse、Stop、SessionStart…），产品上绑在 **thread**。
- **Stop**：JSON `decision:"block"` + `reason` → **自动造一条续跑 user prompt**；也可 exit 2 + stderr。`stop_hook_active` 标明是否已在 Stop 续跑链上。`continue:false` 可压过续跑。
- **SessionStart** `source`：`startup`｜`resume`｜`clear`｜`compact`｜`fork`——恢复／压缩／fork 都有钩。
- **async** 后台 hook：结束信息不立刻新开 turn；闲时等到**下一用户轮**。续力仍主要靠同步 Stop／人／`exec queue`。
- 非托管 hook 要**信任哈希**后才跑。

### 3.3 和 DSH driver／goal 的差别

| | Claude／Codex Stop 续跑 | DSH goal + driver |
|---|---|---|
| 权威「目标还在吗」 | 通常**不在** hook 协议里；靠脚本自管文件或 prompt | **在** Session：`goal/change` + fold |
| 谁决定再开一轮 | hook 脚本 exit／JSON | driver 看 **phase∧activation** + idle |
| 上限 | 脚本自己数／或无限（Stop 可连环） | `maxRounds` → `blocked`；activation 重启卸下 |
| 崩溃后 | transcript／thread 在；hook 配置在；**不**等价 DSH disarm 契约 | 状态 fold 回来；**armed 不继承** |
| 形态 | 用户／团队配置的 shell／MCP | 一等插件服务 + 可选 driver |

一句话：**hooks = 生命周期拦截器；goal = 领域账本。** 可用 hooks 仿真「别停」，但缺 DSH 那种 revision／phase／rounds 一等类型（除非自己在外挂里重做）。

---

## 4. Thread（Codex）vs Session（DSH）

| | Codex **thread** | DSH **Session** |
|---|---|---|
| 产品说法 | 一等：resume／fork／queue 都带 thread id | 一等：Session 日志 + agent 绑定 |
| 持久 | rollout JSONL + store 元数据（对照笔记） | append-only 事件；可选 projection-cache |
| 长程含义 | 「同一条对话很长／可再挂上」 | 「同一条日志很长」+ **另叠** goal／schedule／jobs |
| 外控推进 | `codex exec queue --thread … [--resume]` | followup／schedule／driver；SDK／ACP 面 |

Claude Code 口语里也是 session／transcript，机制上接近「可 resume 的对话文件」，同样**不**自带 goal 状态机。

**Thread／Session 解决的是「对话身份与历史」；不是「完成目标状态机」。** 长程要把两者叠起来用。

---

## 5. 对照速查（面试／设计用）

| 设计问题 | 偏 Claude／Codex 答法 | 偏 DSH 答法 |
|---|---|---|
| 模型停了怎么自动接着干？ | Stop hook block／exit 2；可选 asyncRewake | goal armed + round-driver；或 schedule |
| 「目标」存在哪？ | prompt／文件／自己写的 hook 侧存储 | `goal/change` 事件 |
| 如何防死循环？ | hook 内计数、`continue:false`、人工停 | `maxRounds`／phase／disarm／审批 |
| 进程挂了？ | resume thread／session；半截工具语义产品自定 | **补账密封**；goal fold；默认 disarm |
| 墙钟后再启动？ | cron／外挂／queue；Claude Stop 输入可见 session_crons | `ctx.schedule` |
| 扩展长程行为 | 写 hooks.json／命令钩 | 挂插件：goal／driver／jobs… |

---

## 6. 互学（推断）

| 从 Claude／Codex 可学 | 从 DSH 可学 |
|---|---|
| Stop／asyncRewake 把「停轮」变成扩展点，外挂成本低 | 目标与调度分离；续跑权不随崩溃继承 |
| Thread／queue 对外 API 清晰（Codex） | model-visible ⟺ logged；投影／goal fold 一条链 |
| hooks 信任与 matcher 产品化 | seam／profile 把长程能力装进可裁剪树 |

DSH 仓内若有 `hooks-*` 实验桥，是**适配** Claude／Codex 钩子面，不是用 hooks 替换 `ctx.goals`（见 [zhp-claude](../../zhp-claude/dsh-vs-claude-code.md) §5）。

---

## 还没搞懂

1. Claude `TeammateIdle`／Task 工具与 DSH goal／subagent 的事件级映射。
2. Codex thread-store 与 DSH Session 打开路径对「未闭合 turn」的逐条差异（[zhp-codex](../../zhp-codex/dsh-vs-codex.md) 待办）。
3. 用同一任务分别在三系跑一遍：Stop 续跑 vs goal driver 的 jsonl／transcript 对照。
