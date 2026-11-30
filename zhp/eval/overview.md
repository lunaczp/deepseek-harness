# Agent 评测：业界结构与实践

| | |
|---|---|
| 状态 | 学习中（公开文档归纳） |
| 日期 | 2026-11-30 |
| 基线 | DSH `zhp@2e463137d5` |
| 证据 | **二手**：[Anthropic](./anthropic.md)、[LangSmith](./langsmith.md)、[ABC／agentic-benchmark](./agentic-benchmark.md)；本仓对照 [dsh](./dsh.md) |

> **跳转**见 [05](../05-workspace-conventions.md)。目录 [README](./README.md)。分源深读：Anthropic／LangSmith／ABC 各一篇。

## 一句话

**Agent 评测＝任务＋多次 trial＋分级器，优先确定性验 outcome／不变量；LLM-as-judge 须校准；能力集与回归集分开。**（二手）

---

## 1. 结构词汇

| 词 | 含义 |
|---|---|
| **Task** | 一条用例：输入＋成功标准 |
| **Trial** | 对同一 task 的一次完整跑（需多次抗随机） |
| **Grader** | 打分逻辑；可含多条 assertion |
| **Transcript／trajectory** | 全过程：工具、中间态、消息 |
| **Outcome** | 环境最终态（库／文件／测例），≠ 模型自述 |
| **Eval harness** | 跑任务、录轨迹、打分、汇总的基础设施 |
| **Agent harness** | 被测对象＝脚手架＋模型一体 |
| **Suite** | 同目标下的任务集合 |

单轮：提示→回答→打分。多轮／agent：工具环改环境，错误会放大；前沿模型可能「破题」——写死路径易误杀创造解。

---

## 2. 三类 grader

| 类 | 例 | 强弱 |
|---|---|---|
| **Code／确定性** | 测例 pass、schema、静态分析、副作用检查 | 快、可复现；对合法变体脆 |
| **LLM-as-judge** | 分维 rubric、pairwise、自然语言断言 | 灵活；须与人对齐，可答 Unknown |
| **Human** | SME／标注队列／抽检 | 金标准、校准 judge；贵慢 |

计分：加权阈值／全过二进制／混合。编码 agent 主路径常靠**跑测例**（SWE-bench 类）。

---

## 3. Capability vs Regression

| | Capability（质量／能力） | Regression（回归） |
|---|---|---|
| 问 | 还能爬多高？ | 以前会的还在吗？ |
| 目标 pass | 可从低起步 | 应接近满分 |
| 演化 | 爬坡后可 **graduate** 进回归 | 持续挡回退 |

另有：离线数据集实验 vs 在线生产采样／失败回流（LangSmith 叙事）。

---

## 4. 最佳实践摘要

| # | 实践 |
|---|---|
| 1 | **Outcome／不变量优先**；少锁死精确工具调用序（可验「别删库／别双扣款」） |
| 2 | 任务**可解**：专家能过、有参考解／oracle；长期 0% 先查题与 grader |
| 3 | **多次 trial**（pass@k 等）看稳定性 |
| 4 | **隔离**：每 trial 干净环境；防串态、偷看上一试／git |
| 5 | **验世界不验自述** |
| 6 | Judge 要**校准**；改 prompt／模型后重验 |
| 7 | **先错误分析**（看 transcript）再堆 metric |
| 8 | 能力集与回归集、离线与在线分工清楚 |

轨迹评测（LangSmith／agentevals）：严格 match 适合死流程；宽松／LLM judge 适合开放合理路径。

---

## 5. 与本仓的桥

本仓强在 **harness 行为回归**（snapshot／e2e／世界断言），弱在 **产品级能力榜**。分层落点 → [dsh](./dsh.md)。

## 分源深读

| 源 | 篇 |
|---|---|
| Anthropic 产品／研发手册 | [anthropic](./anthropic.md)（含 pass@k／pass^k） |
| LangSmith 平台＋SDK | [langsmith](./langsmith.md)（含 online／轨迹） |
| ABC 榜严谨性审计 | [agentic-benchmark](./agentic-benchmark.md) |

## 还没搞懂

1. 开源 agentic benchmark 清单与本仓 profile 可复用度。
2. 在线 eval 与本仓 telemetry 的最小对接面（见 [langsmith](./langsmith.md) 开放问）。
3. 本仓若建能力 suite，ABC 三栏的最低勾选集。
