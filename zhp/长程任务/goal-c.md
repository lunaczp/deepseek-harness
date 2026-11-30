# Goal-c：压缩、有无对比、崩溃恢复

| | |
|---|---|
| 状态 | 学习中（源码走读） |
| 日期 | 2026-11-30 |
| 基线 | `zhp@74639158c1` |
| 证据 | 源码 |

> 生命周期 [goal](./goal.md)；get／fold／cell [goal-b](./goal-b.md)。压缩总论 [16](../16-compaction.md)；恢复 [06](../06-session-and-resume.md)。

## 一句话

**压缩不删 goal 权威事件；有 goal＝多一条跨轮完成态与可选自动续跑；崩溃＝先密封半截 turn，再 open／prepare／announce，goal 靠 fold，续跑权默认卸下。**（源码）

---

## 1. 对轮／压缩：goal 还在吗？

**对轮（多 round）**：不「单独处理」goal 领域——每 round 仍是普通 turn 流水；driver 只多写 goal-sourced `user/message`，fold 累加 `roundsStarted`。见 [goal](./goal.md) §4.2。

**压缩后 goal 状态还在吗？** **在（领域态）**，因为：

1. Goal 权威是**全 Session 日志**上的 `goal/change`（及 goal-sourced 消息），不是「当前模型窗口」。
2. Compaction 管的是**下次请求塞进模型的上下文**；不把 goal 改成第二套存储。
3. 重启／`get()` 仍 `stateOf` → fold 全日志（或合法 cache）→ 得到同一 `GoalState`。

因此：**窗口里可能看不到早期聊天，但 `ctx.goals.get()` 仍能看到未完成／已完成 goal。**
若压缩实现**误删**或改写权威 `goal/change`，才是真丢——那是压缩 bug，不是「goal 靠窗口」。细节权威 [16](../16-compaction.md)。

```text
模型窗口（可压扁）     ≠     Goal fold 输入（日志权威）
```

---

## 2. 有 goal vs 没有 goal

同一任务「把报告改到合要求」：

| | **无 goal** | **有 goal** |
|---|---|---|
| 「还在干什么」 | 靠聊天／人记忆；压缩后易糊 | `objective`／`phase`／`roundsStarted` 在日志 |
|  idle 后 | 默认停；等人再说话 | driver 可在 **armed** 时自动再开 Goal Round |
| 轮次上限 | 无领域上限 | `maxRounds`；满则 `blocked` |
| 显式完成 | 人觉得说完了就算 | `complete` → phase=complete，停续跑 |
| `get_goal`／UI | 无稳定视图 | `GoalView`（快照+activation） |
| 崩溃后 | 补账密封；无「目标还差几轮」字段 | fold 仍知 objective／phase／已开轮数；**activation 卸下** |

**有 goal 不自动等于**「崩溃后接着模型半截 token 跑」——半截 turn 仍走补账；goal 只保证**目标账本**还在。

**没 goal 也能**靠 schedule／jobs／人肉多轮干长活；缺的是**同会话完成态机 + 可选 idle 续跑**这一层。

---

## 3. 崩溃后一步步恢复（结合代码）

产品口径：**补账密封，不假装续跑**（[overview](./overview.md)、[06](../06-session-and-resume.md)）。

### 3.1 崩溃瞬间可能有什么

- 日志已有：`goal/change`、部分 `user/message`／`turn/*`／工具事件
- 可能**没有**正常的 turn／step 收尾
- 进程内：旧 cell、旧 **armed** → **全丢**

### 3.2 再打开 Session：先修半截 turn

打开写会话时跑 interrupted 收尾：[`openTurnClosers`](../../packages/core/session/src/repair.ts) → [`interruptedTurnClosers`](../../packages/core/session/src/repair.ts)——为中断的 turn／step／流式输出等**补写密封事件**（未知结果显式记下），避免「半截当成功」。

### 3.3 Agent 再挂上：resume 路径

[`resumeWith`](../../packages/core/agent-loop/src/index.ts) 一带（约 L761–832 量级，以源码为准）：

1. 打开／绑定已有 Session（写打开 → 上面补账）
2. **prepare**：种子／上下文按当前日志重建请求面
3. **announce resume**（会话级「已从中断恢复」信号；不是重放模型 token）
4. 之后才是正常 idle／人消息／工具

### 3.4 Goal 在这条链上的位置

| 步骤 | Goal |
|---|---|
| 补账 | 一般**不**改 `goal/change`；只封 turn 账 |
| Session 可用后 | `stateOf(..., 'goal')` → **重新 fold** → 知 objective／phase／rounds |
| Agent 创建／resume | **disarm**（activation 不继承崩溃前 armed） |
| 若要自动续 | 需再次 `resume`（或等价）→ armed；再靠 driver |

```text
崩溃
  → 再 open Session：interruptedTurnClosers 补密封
  → agent resumeWith：prepare + announce
  → goals：fold 出状态；activation=disarmed
  → （可选）人／工具 resume → armed → idle 后 driver 再排 round
```

### 3.5 和「续跑」的边界

| 会恢复的 | 不会自动恢复的 |
|---|---|
| Goal 快照（日志 fold） | 崩溃前的 armed |
| 已成功写入的 round 计数 | 未写出的预留 round |
| 密封后的 turn 边界 | 半截模型输出当「已完成」 |

---

## 4. 和长程总览的对齐

- **目标层** = 本系列 [goal](./goal.md)／[goal-b](./goal-b.md)／本文。
- **编排** = driver + [37](../37-schedule.md)。
- **上下文** = [16](../16-compaction.md) + 投影；goal 不靠窗口保活。
- **执行** = [18](../18-jobs.md)／subagent；与 goal phase 正交。
- **恢复** = 补账优先；goal 是账本，不是崩溃续跑器。

## 还没搞懂

1. `announce resume` 对模型可见文案的准确内容。
2. blocked／paused 与人插队、`competingQueued` 的完整决策表。
3. 一次真实崩溃＋未完成 goal 的 jsonl 对照。
