# 本仓与 Agent 评测相关的实现

| | |
|---|---|
| 状态 | 学习中（源码／testing 政策） |
| 日期 | 2026-11-30 |
| 基线 | `zhp@2e463137d5` |
| 证据 | 源码；权威 [docs/testing.md](../../docs/testing.md)、[snapshots/AGENTS.md](../../snapshots/AGENTS.md)、[session-snapshot](../../packages/test-support/session-snapshot/README.zh.md)、[llm-replay](../../packages/test-support/llm-replay/README.zh.md) |

> 业界实践见 [overview](./overview.md)；分源 [anthropic](./anthropic.md)／[langsmith](./langsmith.md)／[agentic-benchmark](./agentic-benchmark.md)。目录 [README](./README.md)。评测 TCB：[04](../04-self-evolving-agent.md)。

## 一句话

**本仓评测主轴是 harness／产品面不回归（unit、snapshot、e2e、世界断言）；不是一等「开放任务能力榜＋LLM-as-judge」产品。**（源码归纳）

---

## 1. 测试分层 ↔ 评测角色

| 层 | 命令／位置 | 评什么 | 业界对应 |
|---|---|---|---|
| Unit／coverage | `pnpm run test`／`test:coverage` | 包契约、事件序、HMR；`packages/*/*/src` 行覆盖门 | 脚手架正确性 |
| Real-API e2e | `test:e2e`（需 key，无 key 自 skip） | 真模型＋真 profile 冒烟 | 轻量 **capability** smoke |
| Recorded snapshot | `test:snapshot`；`snapshots/`；`llm-replay` | 录制 transcript 回放；Session／协议／UI；**workspace.expected** | **轨迹回归**＋**outcome 文件树**；keyless replay |
| Expected | `test:expected` | 非会话驱动的 CLI／过程期望 | 确定性输出回归 |
| Perf | `test:bench`；`benchmarks/` | 时延／堆／扩展 | 成本／性能基线（**非**任务对错） |
| Web | `test:web` | 浏览器／ARIA＋会话证据 | 人机面回归 |

政策要点（[testing.md](../../docs/testing.md)）：

- Mock **只**卡昂贵／非确定边界（常为 LLM）；下游真跑。
- **Verify the world**：重跑命令／读文件；不信 agent 自报。
- 模型／协议／人可见非琐碎变更 → **同 PR 更新 snapshot**。
- 真 API：不因「省 key」砍 e2e；self-skip 保无 key CI 绿。

---

## 2. Snapshot＝固定模型流的 trajectory 金样

| 件 | 作用 |
|---|---|
| `snapshots/{session,sdk,acp,web}/` | 会话驱动场景；JSONL 既是回放输入也是期望持久结果 |
| `dsh-llm-replay` | 无 key 回放已录模型流；跑真 agent-loop |
| `dsh-session-snapshot` | manifest、脱敏、规范化、workspace 比较、各 profile 适配器 |
| `workspace.expected/` | 突变场景的**独立 outcome oracle**；record／refresh **不**改写 |
| `test:snapshot:record` | 在线 LLM 录新代；不删已提交 generation |
| `test:snapshot:refresh` | keyless 刷新可比较输出 |

对齐业界：**transcript 可回放**；**outcome 外置**（文件树）；回归用固定模型输出降噪声。
非：开放任务上多次 trial 的 pass@k 能力爬坡。

---

## 3. 与业界实践对照

| 实践 | DSH |
|---|---|
| Outcome > 死路径 | workspace.expected、e2e 读文件／外部断言 |
| Transcript 可回放 | Session JSONL＋snapshot／llm-replay |
| 隔离 trial | 测试自管资源；场景工作区；CI 可靠性 skill |
| Capability vs regression | e2e≈能力冒烟；snapshot／unit≈回归 |
| 多次 trial／pass@k | **无一等**产品套件 |
| 校准 LLM-as-judge | **无一等**；靠人审 snapshot diff／代码断言 |
| 在线采样回流 | 遥测有；**非** LangSmith 式 online eval 产品 |
| 评测不可被 agent 改 | [04](../04-self-evolving-agent.md) TCB；CI 门禁在仓规约 |

`benchmarks/`＝**性能**门禁（session-open、agent-continuation 等负载），勿当成任务对错榜。

---

## 4. 缺口与选用直觉

| 你要… | 本仓现状／建议 |
|---|---|
| 改 loop／工具后别回退 transcript | 更新／跑 `test:snapshot` |
| 证明真模型还能干活 | `test:e2e`／profile 冒烟 |
| 开放任务能力爬坡 | 外挂 SWE-bench 类／自建 suite；仓内未产品化 |
| 主观质量维 | 人工审或外接 judge；仓内无一等 |
| 自演化分数 | 评测集合须在 agent 写权限外（04） |

## 还没搞懂

1. 现有 e2e 覆盖面相对「产品关键路径」的缺口清单。
2. snapshot 与真 API e2e 对同一行为的职责边界是否需显式矩阵。
3. 若引入能力 suite，应落 `benchmarks/` 旁还是独立 `evals/` 树。
