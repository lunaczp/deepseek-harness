# Codex Goal 模式（本地源码）

| | |
|---|---|
| 状态 | 学习中（本地 Codex 仓走读） |
| 日期 | 2026-11-30 |
| 基线 | DSH `zhp@694ca8d9b8`；Codex `/Users/lux/Github/openai/codex` |
| 证据 | 源码；对照 DSH [goal](./goal.md)；总对照 [compare-claude-codex](./compare-claude-codex.md)、[zhp-codex](../../zhp-codex/dsh-vs-codex.md) |

> **跳转**见 [05](../05-workspace-conventions.md)。本目录 [README](./README.md)。

## 一句话

**Codex 有一等 Thread Goal：`Feature::Goals` 下 `/goal` + `create/get/update_goal` 工具 + `GoalService`／runtime 续跑；状态进 `goals` SQLite，并有 `ThreadGoalUpdated` 进 rollout。**（源码）

---

## 1. 入口与开关

| 面 | 位置／行为 |
|---|---|
| Feature | `Feature::Goals`；关则斜杠目录隐藏 `/goal`（`tui/.../slash_commands.rs`、`slash_dispatch.rs`） |
| 人控 | `/goal [<objective>\|clear\|edit\|pause\|resume]`（`goal_display.rs` `GOAL_USAGE`） |
| 空 `/goal` | 打开菜单／摘要；有 objective 则 set；需**已保存** thread（临时会话报错） |
| 协议 | app-server：`thread/goal/get`／`set`／`clear` + Updated／Cleared 通知 |
| 模型工具 | `ext/goal`：`CREATE_GOAL`／`GET_GOAL`／`UPDATE_GOAL`（`spec.rs`） |
| 扩展安装 | `codex_goal_extension::install_with_backend`；`GoalExtension` |

说明文案：`SlashCommand::Goal` → “set or view the goal for a long-running task”。

---

## 2. 领域模型

`ThreadGoal`（`state/src/model/thread_goal.rs`／protocol／TS schema）：

| 字段 | 含义 |
|---|---|
| `thread_id`／`goal_id` | 绑一条 thread；goal 有自己的 id |
| `objective` | 用户／工具设定的目标正文 |
| `status` | 见下表 |
| `token_budget`／`tokens_used` | 可选 token 预算与已用 |
| `time_used_seconds` | 墙上已用时间 |
| `created_at`／`updated_at` | 时间戳 |

**Status**（协议 TS 为 camelCase；Rust DB 多为 snake_case）：

| Status | 终端？ | 备注（UI 文案） |
|---|---|---|
| `active` | 否 | 进行中 |
| `paused` | 否 | 人 pause |
| `blocked` | 否 | UI 标 stalled |
| `usage_limited` | 否 | 用量限制 |
| `budget_limited` | **是** | token 预算耗尽 |
| `complete` | **是** | 完成 |

`is_terminal` ≈ `budget_limited`｜`complete`（state 模型）。

与 DSH phase（`active`／`paused`／`blocked`／`complete`）同族；Codex **多**了 usage／budget 两档，并用 **token 预算**作硬闸，而不是 DSH 的 `maxRounds`＋`activation`。

---

## 3. 存哪／权威

| 层 | 内容 |
|---|---|
| **goals DB** | `goals_1.sqlite`／`thread_goals`（`state` 的 goals 库；另有 continuation deferrals 迁移） |
| **rollout** | `EventMsg::ThreadGoalUpdated`（`GoalSetOutcome::thread_goal_updated_item`） |
| **runtime** | `GoalRuntimeHandle`：记账、idle 续跑、steering；resume 时 `restore_thread_runtime_after_resume` |
| **预览** | 元数据 preview 可用 objective 填（thread-store） |

和 DSH：**DSH 权威主要在 Session `goal/change` 事件 fold**；Codex **另有独立 goals SQLite**，rollout 事件作线程时间线／同步，不是「只靠对话 JSONL fold」一条路。

人改目标走 `UserGoalUpdate`（`core/src/context/user_goal.rs`）：host 注解 provenance；**禁止**从工具输出／自动 continuation 伪造 user.goal。

---

## 4. 续跑怎么踢

扩展 crate：`codex-rs/ext/goal/`。

1. **`GoalRuntimeHandle`**：idle 时用 `StartIfIdleSubmission`／continuation steering（`runtime.rs`＋`steering.rs`）。
2. **续跑提示模板**：`templates/goals/continuation.md`——强调 objective 持久、勿缩小成功标准、看 worktree 证据、no-progress／completion audit、预算数字。
3. **预算**：`accounting`；触顶 → `budget_limited` + `budget_limit.md` 一类提示。
4. **Resume**：paused／blocked／usage_limited 可弹「是否 resume goal」（`thread_goal_actions.rs` `maybe_prompt_resume_paused_goal_after_resume`）；并 `emit_resume_goal_snapshot`。

因此 Codex goal **自带调度味**（runtime 续跑＋预算），不完全是 DSH「GoalService 只管状态、driver 另挂」的切法——但仍有人控 pause／resume／clear。

---

## 5. 和 DSH Goal 对照（短）

| | Codex Thread Goal | DSH `ctx.goals` |
|---|---|---|
| 产品入口 | `/goal`（feature 门） | `/goal`＋`tool-goal` |
| 会话单元 | **thread** | **Session** |
| 持久 | **goals SQLite** + rollout 事件 | **Session 事件** `goal/change`（+ goal-sourced 消息计 round） |
| 上限 | **token_budget**／usage | **maxRounds** → blocked |
| 续跑武装 | runtime／status（resume 可提示恢复） | 进程内 **activation**；崩溃默认 disarm |
| 续跑实现 | `ext/goal` GoalRuntime + continuation 模板 | 可选 `goal-round-driver` |
| 工具名 | create／get／update_goal（extension） | 同名族（`tool-goal`） |

两边都是「同会话一条长目标 + phase 族」；**不要**再把 Codex 说成「只有 hooks、没有 goal」。

---

## 6. 源码地图（速查）

```text
tui/          slash_command Goal、goal_menu、goal_display、thread_goal_actions
app-server/   thread_goal_processor（get/set/clear、resume snapshot）
ext/goal/     GoalService、GoalRuntimeHandle、tools、continuation 模板
state/        ThreadGoal 模型、goals_1.sqlite、migrations
core/         context/user_goal.rs（人控注入）
protocol/     ThreadGoal* 事件与 schema
```

## 还没搞懂

1. agent 树（guardian／subagent）如何分摊 `tokens_used` 与 root accounting。
2. continuation deferrals 表与 Stop hooks 续跑的优先级。
3. fork thread 时 goal 继承规则（见 `thread_fork_goal.rs`）细读。
