# Goal-b：get／fold／cell／存哪／重启

| | |
|---|---|
| 状态 | 学习中（源码走读） |
| 日期 | 2026-11-30 |
| 基线 | `zhp@74639158c1` |
| 证据 | 源码 |

> 生命周期见 [goal](./goal.md)。压缩／有无对比／崩溃见 [goal-c](./goal-c.md)。

## 一句话

**`get()` = 当前 agent + 投影 cell 的 fold 结果 + 进程 activation；cell 是会话内增量缓存，不是第二套权威存储。**（源码）

---

## 1. `ctx.goals.get()`

[`get`](../../packages/goal/goal/src/index.ts#L273)：

1. `requireAgent()` → 当前 `Agent`
2. [`requireGoalState`](../../packages/goal/goal/src/index.ts#L555)：`sessionProjections.stateOf(agent.session, 'goal')` → `GoalState`
3. `GoalState` → `GoalSnapshot`；[`activationOf`](../../packages/goal/goal/src/index.ts#L592) → `GoalView`

无 goal 事件 → `null`。`GoalView` = 快照 + `activation`。

---

## 2. Fold 干什么

[`packages/goal/goal/src/fold.ts`](../../packages/goal/goal/src/fold.ts)：`FoldFn`，纯函数，扫事件 → `GoalState`。

| 事件 | 作用 |
|---|---|
| `goal/change` | 整表换成 `next`（权威快照） |
| `user/message` 且 `source.kind==='goal'` | 校验 id／revision；**`roundsStarted = max(旧, source.round)`** |
| 其它 | 忽略 |

写路径 `apply`／`create`／`complete` 与 fold 同一套 `GoalState`／`GoalSnapshot` 类型；读侧不另造第二真相。

---

## 3. Cell 与 `stateOf`

[`sessionProjections`](../../packages/session/session-projection/src/index.ts)：

| API | 含义 |
|---|---|
| `cellFor(session, key)` | 取／建该 Session 上 key 的投影 cell |
| `stateOf(session, key)` | 对该 cell **fold 到最新** 再返回当前态 |

Goal 注册：[`registerGoalProjection`](../../packages/goal/goal/src/index.ts#L250) → key=`'goal'`，`fold` + `initial`。

**Cell 语义（源码归纳）：**

- **增量**：记住已 fold 到哪条事件；新 append 从该点继续。
- **会话内缓存**：绑定打开的 Session 对象生命周期。
- **非权威**：权威仍是日志；cell 丢了可全量重 fold。

`get()` 每次走 `stateOf`，不是裸读未更新缓存。

---

## 4. Fold 结果「存哪」

| 层 | 存什么 | 寿命 |
|---|---|---|
| Session 日志 | `goal/change`、goal-sourced `user/message` | 持久 |
| Projection cell | 已 fold 的 `GoalState` + 游标 | **进程内、该 Session 打开期间** |
| `activation` WeakMap | armed／disarmed | 进程内；agent／goal 换绑即丢 |

**没有**单独 `goals.db`。磁盘上只有日志里的事件。

可选加速：[`session-projection-cache`](../../packages/session/session-projection-cache/) 可把投影快照落盘再 hydrate——**派生缓存**，权威仍是日志；与 Goal 领域模型无关。

---

## 5. 重启后要不要重新 fold？

**要。** Session 从磁盘打开 → 新进程无旧 cell／activation → `stateOf` 对该 Session 建新 cell → 按日志 fold（或 cache hydrate 后再跟增量）。
`activation` **默认 disarmed**（resume／`agent/created` 亦 disarm）。
故：**重启后 goal 内容在，自动续跑权不在**；要人／工具显式 `resume`（或等价）再 armed。

```text
进程退出前：logs 有 goal/change；cell 在内存；可能 armed
进程重启后：logs 同上；新 cell 从日志 fold；activation=disarmed
```

---

## 6. 和「内存状态」一句话对齐

| 说法 | 准吗 |
|---|---|
| Goal 只存在内存 | **否**（状态进 Session） |
| Goal 另有独立存储 | **否** |
| 读侧有内存投影 | **是**（cell） |
| 续跑武装只在内存 | **是**（activation） |

## 还没搞懂

1. projection-cache 对 key=`goal` 是否默认开启、失效条件。
2. 多 agent／同 Session 投影共享边界。
