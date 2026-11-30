# 长程任务：设计与本仓实现

| | |
|---|---|
| 状态 | 学习中（源码／既有 zhp 归纳） |
| 日期 | 2026-11-30 |
| 基线 | `zhp@2c6f0738cf` |
| 证据 | 源码 + 既有笔记；权威见各包 README／`docs/architecture.md` |

> 证据约定：**实测** = 本机跑过；**源码** = 读仓库确认；**二手** = 外部文档；**推断** = 尚未验证。
> **跳转**见 [05](../05-workspace-conventions.md)。心智总览 [1000](../1000-harness-mental-model.md)。目录说明 [README](./README.md)。
> Goal 走读系列：[goal](./goal.md) → [goal-b](./goal-b.md) → [goal-c](./goal-c.md)。
> 与 Claude／Codex 长程对照：[compare-claude-codex](./compare-claude-codex.md)；Codex Goal 专篇：[codex-goal](./codex-goal.md)。

## 一句话

**长程不是把上下文无限拉长，而是可恢复的状态 + 有界窗口 + 可中断的执行面：目标与进度进账本，单步只投影必要历史，长副作用进后台，崩溃补账密封而不假装续跑。**（源码归纳）

---

## 1. 问题拆成四层

| 层 | 要解决什么 | 设计关键词 |
|---|---|---|
| **目标** | 跨很多轮「还在干什么」 | 显式 objective／phase／上限；不靠聊天隐式记忆 |
| **编排** | 谁推动下一步 | 人触发／idle 续跑／墙钟投递；与「一次模型调用」解耦 |
| **上下文** | 窗口装不下 | 权威日志 ≠ 每次全量进模型；压缩／投影保有界 |
| **执行** | 工具／子任务很久 | 后台 job、子代理、可取消、可观测 |

压舱石：**恢复策略**——半截流／半截工具不可假装已知；密封未知后再开新轮。

---

## 2. 本仓不是「一个长程包」

能力叠出来（各篇为事实之家）：

```text
同会话长目标     → goal（状态进日志）+ 可选 goal-round-driver 续跑     [36]
跨时钟再启动     → schedule（墙钟投递进 Session）                      [37]
单轮里干很久     → jobs（登记／读／杀；不阻塞 loop）                    [18]
委派一块子任务   → subagent / workflow                                 [29][28]
上下文顶满       → token-meter + compaction（surface replace）         [15][16]
进程挂了         → resume「补账」关 turn，不续命                       [06]
```

| 机制 | 角色 | 笔记 |
|---|---|---|
| `ctx.goals` | 同会话至多一条持久目标；`goal/change` 事件溯源 | [36](../36-goal.md) |
| `goal-round-driver` | idle 时自动排 Goal Round；**不是** goal 本体 | [36](../36-goal.md) |
| `ctx.schedule` | 墙钟定时投递；与 idle 驱动不同 | [37](../37-schedule.md) |
| `ctx.jobs` | 后台工作抽象；生产方仍拥有 OS 进程 | [18](../18-jobs.md) |
| compaction | 早段摘要进 surface；原事件仍在日志 | [16](../16-compaction.md) |
| Session／resume | append-only；interrupted turn closers | [12](../12-session-implementation.md)、[06](../06-session-and-resume.md) |
| turn／step | turn = 驱动围栏；step = 一次模型+工具 | [02](../02-request-lifecycle.md)、architecture |

用 [1000](../1000-harness-mental-model.md) 的话说：脊（loop）只管步进；长程是肉上的 goal／jobs／schedule；血（Session）跨轮记真相。

---

## 3. 实现要点

### 3.1 状态与调度分离

Goal 持久 objective／phase／rounds／revision；谁在空闲时再踢一轮是可选 driver。持久 phase：`active`｜`paused`｜`blocked`｜`complete`。进程本地 `activation`（armed／disarmed）**不落盘**——resume／fork 后 active 也会 disarmed，需显式再 arm（[36](../36-goal.md)）。

### 3.2 权威在日志，模型看投影

Session 只能追加；`deriveMessages()`／Surface 才是模型窗口。日志可以很长，**每个 step 的窗口仍有界**。compaction 用 `replace` 遮早段，不删原事件（[16](../16-compaction.md)、[12](../12-session-implementation.md)）。不变量：model-visible ⟺ logged。

### 3.3 Turn／Step 是安全边界

长程跨很多 turn。恢复路径：写锁 open → 合成 closers 把未闭合 turn 标 `interrupted` 等 → 再交给后续轮次；不续跑半截工具／半截流（[06](../06-session-and-resume.md)）。

### 3.4 长副作用有独立执行面

`ctx.jobs.start` 登记后台活；模型用 `job_*` 读／列／杀；完成可通知。运行时不拥有 OS 进程——真正 spawn 仍在 bash／subprocess 等生产方（[18](../18-jobs.md)、[17d](../17d-subprocess.md)）。

### 3.5 上限与闸门

`defaultMaxGoalRounds`（默认 256）、`blocked`／`paused`、人控 create／resume 等，避免无界自循环（[36](../36-goal.md)）。计划模式／todo 是另一类「软指引／清单」，不是会话级 goal（对照 [33](../33-plan-mode.md)）。

---

## 4. 和编排的边界（易混）

| 能力 | 是什么 | 不是什么 |
|---|---|---|
| goal | 同会话完成目标 + phase | 调度器；并行多目标 |
| schedule | 墙钟投递消息／开对话 | idle 续跑 |
| jobs | 可观察的后台工作 | agent-loop 本身 |
| plan mode | 提示词＋评审闸 | 持久 objective 状态机 |
| todo_write | 实现清单 | 跨恢复的 goal 权威 |
| subagent | 委派子会话／激活 | 父会话 goal 的替代品 |

---

## 还没搞懂

1. Goal Round 与普通 turn 在 jsonl 事件序上的完整对照（待实测）。
2. schedule 投递与已有 open turn／inbox 的抢占规则细读。
3. jobs 完成通知「忙则注入下一步，闲则 wakeup」与 loop inbox 的时序。

---

## Q&A

**Q: 长程任务在本仓对应哪个包？**
A: 没有单包。goal（意图）+ 可选 driver／schedule（推进）+ compaction（窗口）+ jobs／subagent（执行）+ Session／resume（账本与恢复）叠成。

**Q: 和 todo list／plan 差在哪？**
A: todo 是清单；plan 是软指引+评审；goal 是会话级 objective＋phase＋续跑契约，权威在 `goal/change` 事件。

**Q: 上下文爆了怎么办？**
A: `tokenMeter.measure` 参与定价；compaction 把早段收成摘要 surface，近期保留；原日志可审计／重建投影。

**Q: 工具执行到一半进程挂了？**
A: 不续跑。恢复补 `interrupted` 等闭合事件；下一轮模型读账本再决定。半截副作用可能已发生，日志不假装没发生。

**Q: 如何避免无限自循环？**
A: `maxGoalRounds`、phase `blocked`／`paused`、activation 默认需人 re-arm、以及审批／权限闸门。

**Q: 多 agent 长程怎么放？**
A: subagent／workflow 委派子块；父会话仍靠 Session／goal 看见边界。lineage 与 scope 隔离贡献（[29](../29-subagent.md)、[23](../23-scope.md)）。

**Q: 「状态与调度分离」具体指什么？**
A: 持久层只回答「目标是什么、处在哪一 phase」；「现在要不要再跑一轮」由 driver、人命令或 schedule 决定，避免把调度定时器写进领域状态里无法恢复或无法关掉。
