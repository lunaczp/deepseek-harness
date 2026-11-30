# LangSmith Evaluation：设计与实现面

| | |
|---|---|
| 状态 | 学习中（公开文档归纳） |
| 日期 | 2026-11-30 |
| 基线 | DSH `zhp@b08c130caf` |
| 证据 | **二手**：[Evaluation](https://docs.langchain.com/langsmith/evaluation)、[Evaluation concepts](https://docs.langchain.com/langsmith/evaluation-concepts)、[evaluate agents](https://docs.langchain.com/langsmith/evaluate-llm-application)、[trajectory evals](https://docs.langchain.com/langsmith/trajectory-evals)、[complex agent](https://docs.langchain.com/langsmith/evaluate-complex-agent)、[openevals](https://docs.langchain.com/langsmith/openevals)；未跑本机 SDK |

> 目录 [README](./README.md)。总览 [overview](./overview.md)；本仓 [dsh](./dsh.md)；对照 [anthropic](./anthropic.md)、[agentic-benchmark](./agentic-benchmark.md)。

## 一句话

**LangSmith 把评测做成可部署平台：Offline＝Dataset／Example／Experiment；Online＝Run／Thread 上参考无关打分；Evaluator 工作区级可复用；SDK `evaluate`／`aevaluate`＋UI／规则触发；agent 轨迹用 `agentevals`（匹配或 LLM judge）叠在 trace 上。**（二手）

---

## 1. 设计目标

| 目标 | 文档叙事 |
|---|---|
| 全生命周期质量 | 开发离线 → 上线在线 → 失败回流数据集 |
| 可复现实验 | 同 Dataset 多 Experiment 对比 prompt／模型／工具 |
| 与观测一体 | Trace／Run 既是调试对象，也是 online／回流原料 |
| 降低起步成本 | UI 评测器、Playground、`openevals`／`agentevals` 预制 |

部署形态：Cloud／Hybrid／Self-hosted（平台 setup）；本文只记评测语义，不审计部署。

---

## 2. Offline vs Online

| | Offline | Online |
|---|---|---|
| 跑在 | **Dataset**（Examples） | Tracing project 的 **Runs／Threads** |
| 数据 | inputs＋可选 **reference outputs**＋metadata | 仅真实 inputs／outputs／中间步；**无参考答** |
| 时机 | 发版前：benchmark／unit／regression／backtest | 生产：监控、异常、采样反馈 |
| 配置入口 | Evaluation／SDK／Playground | Observability 规则、采样率、花费上限 |
| 典型 evaluator | 可参考对照（正确性、exact、参考 LLM） | 安全／格式／启发式／**reference-free** LLM |

反馈环：线上差轨迹 → 加进 Dataset → 离线 Experiment 验修 → 再部署。

生命周期示意（概念）：Development／Testing（Offline）→ Deployment／Monitoring（Online）→ Iteration（Both）。

---

## 3. 核心对象

### Offline

| 对象 | 含义 |
|---|---|
| **Dataset** | Example 集合 |
| **Example** | `inputs`；可选 `reference outputs`（**不**进应用，只进 evaluator）；可选 metadata |
| **Experiment** | 某一应用版本在整集上的跑批：每例输出、分数、trace |
| **Split／Version** | 子集分割；改 Example 自动版本，可钉 CI |

数据集来源：手搓 10–20 起步；历史 trace（差评／启发式／LLM 挑）；合成扩展。

### Online

| 对象 | 含义 |
|---|---|
| **Run** | 一次执行 trace：入出、子步、标签、延迟等 |
| **Thread** | 多轮会话上的相关 Run 集合；可整会话打分（连贯、主题） |

多轮 online 变量（文档）：`all_messages`／`human_ai_pairs`／`first_human_last_ai` vs **`trajectory`**（含工具调用与结果的扁平时序）。

### Evaluator

| 面 | 说明 |
|---|---|
| 作用域 | **Workspace 级**；可挂多个 Dataset／agent 环境；采样／过滤／花费按附着点配 |
| Offline 入参 | Example＋Run（实际输出与中间步） |
| Online 入参 | 仅 Run（无 reference） |
| 输出 feedback | `{ key, score|value, comment? }` 字典或列表 |
| 技术 | Human（标注队列／pairwise）；**Code**；**LLM-as-judge**；Decision model（如 Jev 分型题）；**Pairwise** |
| 触发 | Evaluators 页、Playground、SDK、Rules 自动 |

**Reference-free**（安全、schema、长度、语气…）可跨 offline／online；**Reference-based** 仅 offline。

文档区分：**Evaluation**＝按 metric 相对比较；**Testing**＝必须全过才能上线；metric 可升级成回归断言。可用 pytest／Vitest 写评测。

---

## 4. 实现：SDK 跑批

典型四步（[evaluate agents](https://docs.langchain.com/langsmith/evaluate-llm-application)）：

1. **Target**：`(inputs) -> outputs`；常 `@traceable`／wrap 客户端以录中间步。
2. **Dataset**：`Client.create_dataset`／`create_examples`。
3. **Evaluator**：本地函数 `(inputs, outputs, reference_outputs) -> bool|score|EvaluationResult`，或 UI 定义。
4. **Run**：`client.evaluate`／`aevaluate`（Python 大批量建议异步）或 TS `evaluate`；关键参：`data`、`evaluators`、`max_concurrency`、`experiment_prefix`、`metadata`（`models`／`prompts`／`tools` 填实验表列）、`num_repetitions`。

结果在 UI Experiment 表：按例分数、trace、与他实验对比；metadata 可 Group by。

开源辅助：

| 包 | 用途 |
|---|---|
| **openevals** | 通用预制（含 LLM-as-judge）；结果可记为 LangSmith feedback |
| **agentevals** | **轨迹**专用：匹配或 LLM judge |

---

## 5. Agent／轨迹评测

文档立场：复杂 agent 宜**部分分**，勿只终点对错。

### `agentevals` 轨迹匹配

| Mode | 含义 | 场景 |
|---|---|---|
| `strict` | 消息／工具调用序完全一致 | 政策：必须先查再授权 |
| `unordered` | 同工具集合，序任意 | 检索多源无关序 |
| `subset` | 实际 ⊆ 参考（无多余） | 防滥调工具 |
| `superset` | 实际 ⊇ 参考（可多） | 至少完成必做步 |

另：自定义 subsequence 比例（complex agent 教程）给部分分。

### LLM 轨迹 judge

可无参考轨迹；有则可对照。更灵活、更贵、更非确定——与 Anthropic「少锁死路径」一致：严匹配适合死流程，开放合理路径用 judge。

### 多层评测策略（complex agent）

常见拆：单工具／检索质量 → 最终答 → 轨迹子序列；可同 Dataset 多 evaluator 或分集。

---

## 6. 与 DSH／他篇

| LangSmith | DSH（[dsh](./dsh.md)） |
|---|---|
| Dataset＋Experiment | snapshot 场景／manifest；无一等「实验 UI」产品 |
| Online＋回流 | 遥测有；**无一等** online evaluator／失败→用例产品环 |
| `evaluate` 并发＋repetitions | `test:e2e`／snapshot 跑法不同；无一等 pass@k |
| Trace＝评测载体 | Session／llm-replay 是回归载体 |
| `agentevals` 路径匹配 | Anthropic／本仓更偏 outcome；snapshot 偶锁序须谨慎 |

与 [anthropic](./anthropic.md)：概念对齐（能力／回归、多 grader）；LangSmith 多**平台对象与 SDK**。与 [agentic-benchmark](./agentic-benchmark.md)：平台不保证 task／outcome 有效——榜与 Dataset 仍可用 ABC 审。

## 还没搞懂

1. Self-hosted LangSmith 与本仓 CI 密钥／数据驻留的最小对接。
2. Thread `trajectory` 变量与 DSH Session 事件投影的字段映射。
3. Decision model（Jev）与仓内人审 snapshot 的替代边界。
