# 长程任务/

本目录梳理 DSH 里「跨很多轮／很长墙钟／很长执行」如何落地：目标状态、推进、有界上下文、后台执行与恢复。不占用 `zhp/` 流水编号。

| 文件 | 内容 |
|---|---|
| [overview.md](./overview.md) | 总览：分层、本仓机制图、设计要点、文末 Q&A |
| [goal.md](./goal.md) | Goal 两轴状态；create → round → complete；账本示意 |
| [goal-b.md](./goal-b.md) | `get`／fold／cell；结果存哪；重启再 fold |
| [goal-c.md](./goal-c.md) | 压缩后 goal；有无对比；崩溃补账＋disarm |
| [compare-claude-codex.md](./compare-claude-codex.md) | 长程对照：DSH／Claude hooks／Codex thread＋goal |
| [codex-goal.md](./codex-goal.md) | Codex `/goal`：Feature、ThreadGoal、SQLite、runtime 续跑 |

相关主线笔记（事实仍归各篇）：[06](../06-session-and-resume.md) 恢复、[12](../12-session-implementation.md) Session、[16](../16-compaction.md) 压缩、[18](../18-jobs.md) jobs、[29](../29-subagent.md) subagent、[36](../36-goal.md) goal 包地图、[37](../37-schedule.md) schedule、[28](../28-workflow.md) workflow。
