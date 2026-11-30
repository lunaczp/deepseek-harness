# Goal：状态、create → round → complete

| | |
|---|---|
| 状态 | 学习中（源码走读） |
| 日期 | 2026-11-30 |
| 基线 | `zhp@74639158c1` |
| 证据 | 源码；包地图仍见 [36](../36-goal.md) |

> **跳转**见 [05](../05-workspace-conventions.md)。本目录 [README](./README.md)；投影／get [goal-b](./goal-b.md)；压缩／对比／崩溃恢复 [goal-c](./goal-c.md)；总览 [overview](./overview.md)。

## 一句话

**Goal = 同会话一条持久「完成目标」状态机（事件进 Session）；自动续跑是可选 driver，不是 GoalService 本身。**（源码）

---

## 1. 参与方

| 角色 | 包／键 | 职责 |
|---|---|---|
| 领域 | `ctx.goals`（`GoalService`） | create／pause／resume／complete／…；写 `goal/change` |
| 调度 | `goal-round-driver` | idle／`goal/changed` → 排 Goal Round |
| 模型入口 | `tool-goal` | `get_goal`／`create_goal`／`update_goal` |
| 人入口 | `command-goal` | `/goal` |
| 权威账本 | Session 日志 | `goal/change` + goal-sourced `user/message` |

---

## 2. 两轴状态

| 轴 | 值 | 是否持久 |
|---|---|---|
| **phase** | `active`／`paused`／`blocked`／`complete` | 是（`goal/change`） |
| **activation** | `armed`／`disarmed` | **否**（进程内存；resume／`agent/created` → disarmed） |

- 未完成 goal **不能**被另一个 `create` 顶掉；仅 `complete` 后可换新 id。
- 变更 CAS：`{ id, revision }`；每次获准变更 `revision++`。
- `active ∧ armed` → driver 可续；其它组合不自动续。

实现：[`GoalService`](../../packages/goal/goal/src/index.ts#L305) 一带。

---

## 3. 不是「只靠内存」

| | 持久（Session） | 进程本地 |
|---|---|---|
| 内容 | `goal/change` 快照；goal-sourced `user/message` 推 `roundsStarted` | `activation`（`WeakMap`） |
| 读法 | fold／`sessionProjections` key=`goal` | 拼进 `GoalView` |
| 崩溃后 | 日志还在 → 再 fold | 一律当 disarmed |

**没有**单独 goal KV／失败库。恢复 = 重放 Session；自动续跑权不随崩溃继承。详见 [goal-b](./goal-b.md)。

---

## 4. create → round → complete

### 4.1 Create

[`create`](../../packages/goal/goal/src/index.ts#L305)：校验 → 禁止顶未完成 goal → `revision=1` `phase=active` `roundsStarted=0` → `append('goal/change')` → 内存 **armed** → `emit goal/changed`。

### 4.2 Round（driver）

监听在 [`ctx.effect(function* (){…})`](../../packages/goal/goal-round-driver/src/index.ts#L261) 内：

| 触发 | 作用 |
|---|---|
| `agent/status` → idle | `requestDrive` |
| `goal/changed` | `needsCheckpoint` + `requestDrive` |

[`drive`](../../packages/goal/goal-round-driver/src/index.ts#L146)：

1. 须 active∧armed∧idle 等；可选 `sessions.flush`
2. 满额 → `goals.block(round-limit)`
3. **`round = roundsStarted + 1`（先预留，未计入 fold）**
4. `renderGoalRoundPrompt` → `followup` 带 `source={kind:goal, goalId, revision, round}`
5. inbox claimed → [`agent/pre-step`](../../packages/goal/goal-round-driver/src/index.ts#L387) 双检 → `startsRequestSeries`
6. 真正写出 `user/message` 后，[`fold.ts#L321–L330`](../../packages/goal/goal/src/fold.ts#L321)：**`roundsStarted = source.round`**

之后普通 turn／step；再 idle 可排下一 round。

### 4.3 Complete

`update_goal` + `complete` → [`goals.complete`](../../packages/goal/goal/src/index.ts#L393) → phase=`complete`、**disarm** → `goal/change`。
goal-round 权威下可 defer `<goal_complete>` wrapup（[`tool-goal`](../../packages/goal/tool-goal/src/index.ts#L294)）。此后不再 drivable。

### 4.4 账本示意

```text
goal/change create          roundsStarted=0
user/message source=goal r=1  → fold rounds=1
… turn/step …
user/message source=goal r=2  → rounds=2
goal/change complete
```

---

## 5. 易混点

1. create **不耗** round；第一轮是 driver（或等价）送来的 `round=1`。
2. **先预留、后计数**：queued 失败不涨 `roundsStarted`。
3. **状态 ≠ 调度**：GoalService 只管日志＋activation；踢轮是 driver。
4. 与 plan／todo 边界见 [overview](./overview.md) §4、[36](../36-goal.md)。

## 还没搞懂

1. Goal Round 与普通 turn 的完整 jsonl 实测序。
2. 人插队与 `competingQueued`／stale 预留的边界用例。
