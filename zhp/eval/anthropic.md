# Anthropic：Demystifying evals for AI agents

| | |
|---|---|
| 状态 | 学习中（公开文归纳） |
| 日期 | 2026-11-30 |
| 基线 | DSH `zhp@b08c130caf` |
| 证据 | **二手**：[Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)（2026-01-09）；附录框架为产品介绍非实现审计 |

> 目录 [README](./README.md)。总览 [overview](./overview.md)；本仓 [dsh](./dsh.md)；对照 [langsmith](./langsmith.md)、[agentic-benchmark](./agentic-benchmark.md)。

## 一句话

**Anthropic 把 agent 评测写成产品／研发方法论：task／trial／grader／transcript／outcome／双 harness；优先验环境 outcome；capability 与 regression 分轨；用 pass@k／pass^k 处理非确定；路线图强调早建小集、隔离环境、读 transcript。**（二手）

---

## 1. 设计目标

| 动机 | 文中说法 |
|---|---|
| 走出「生产才发现问题」的反应循环 | 改完更差却无法量化；eval 让行为变化在用户前可见 |
| 编码成功定义 | 早期强制把「什么叫好」说清楚；后期守质量条 |
| 模型升级速度 | 有 suite 可在几天内对照强弱并调 prompt；无则数周手工测 |
| 与研究协作 | 产品 metric 可成为研究优化目标 |

文中强调：**评测的是 agent harness＋模型一体**，不是裸模型。Claude Code／Agent SDK 被举为 harness 例。

---

## 2. 核心概念

| 词 | 定义（文） |
|---|---|
| **Task** | 单条用例：输入＋成功标准 |
| **Trial** | 对同一 task 的一次完整尝试（抗随机） |
| **Grader** | 打分逻辑；可含多条 assertion／check |
| **Transcript** | 全过程记录（工具、中间态、消息）；API 视角常为整段 messages |
| **Outcome** | 环境最终态（如库里有没有订票），≠ transcript 末句自述 |
| **Evaluation harness** | 跑任务、并发、录轨迹、打分、汇总的基建 |
| **Agent harness** | 使模型成 agent 的脚手架（工具编排等） |
| **Suite** | 同目标下的任务集合 |

单轮：提示→回答→打分。多轮 agent：工具改环境，错误放大；前沿模型可能「破题」（例：τ2-bench 订票政策漏洞被当成更好用户解却判失败）——死锁路径易误杀创造解。

---

## 3. Grader 三类与计分

| 类 | 方法例 | 强弱 |
|---|---|---|
| **Code／确定性** | 字符串／测例／静态分析／outcome／工具调用／transcript 指标 | 快、可复现；对合法变体脆 |
| **Model／LLM-as-judge** | Rubric、自然语言断言、pairwise、参考对照、多 judge | 灵活；须与人对齐 |
| **Human** | SME、众包、抽检、A/B、标注一致性 | 金标准、校准；贵慢 |

计分：加权阈值／全过二进制／混合。文明确建议：**能确定性就确定性**；路径死锁（必须某工具序）过刚，优先验产出。

### 按 agent 类型的惯用组合

| 类型 | 主信号 | 辅信号 |
|---|---|---|
| **Coding** | 测例 pass（SWE-bench Verified、Terminal-Bench） | 代码质量启发式／LLM rubric；transcript 工具行为 |
| **Conversational** | 库／工单等 **state_check**；常需 **用户模拟 LLM** | 共情／政策 grounding rubric；τ／τ2-Bench |
| **Research** | 可核验事实 exact；groundedness／coverage／来源质量 | 开放综合靠校准过的 LLM；BrowseComp 类「易验难解」 |
| **Computer use** | 沙箱／真机上的 URL、页态、后端态、文件／配置脚本（WebArena、OSWorld） | 工具选型（DOM vs 截图）效率维 |

文中给了 coding／support 的**示意 YAML**（多 grader＋latency／token 指标）；实践上常缩到「测例＋一条质量 rubric」。

---

## 4. Capability vs Regression

| | Capability／质量 | Regression |
|---|---|---|
| 问 | 还能爬多高？ | 以前会的还在吗？ |
| 目标 pass | 可从低起步（hill to climb） | 近满分；掉分＝坏了 |
| 演化 | 高 pass 可 **graduate** 进回归 | 持续挡回退 |

Descript：质量基准与回归两套 suite。Bolt：静态分析＋浏览器 agent＋LLM judge。

---

## 5. 非确定：pass@k 与 pass^k

| 指标 | 含义 | k↑ |
|---|---|---|
| **pass@k** | k 次里至少一次成功 | 升高（更多「进球机会」） |
| **pass^k** | k 次全部成功 | 下降（一致性更严） |

k=1 时两者等于单次成功率；k 大时叙事相反。产品：一次成功即可用 → pass@k；顾客期望次次稳 → pass^k。编码常关心 **pass@1**。

---

## 6. 从零到一路线图（实现／运维侧）

| 步 | 要点 |
|---|---|
| 0–1 | 早建；20–50 条来自真失败即可；从手工验收／工单转用例 |
| 2 | 任务 unambiguous；专家能过；有 **reference solution**；0% pass@100 先查题／grader |
| 3 | **正反例平衡**（该搜／不该搜），防片面优化 |
| 4 | Eval harness≈生产行为；**每 trial 干净环境**；防共享态／翻 git 偷看 |
| 5 | 优先 outcome；部分分；LLM judge 给人校准、「Unknown」出路、分维独立 judge；防作弊 |
| 6 | **读 transcript**——失败是否公平；Anthropic 投工具看轨迹 |
| 7 | 防 **饱和**（满分无改进信号）；分数须经 transcript 审计再采信（CORE-Bench／METR 错配例） |
| 8 | 基建有专队；任务由域／产品贡献；eval-driven：先写能力条再爬山 |

### 与其他方法叠用

自动化 eval、生产监控、A/B、用户反馈、手工读轨迹、系统人评——瑞士奶酪多层；eval 主攻上线前／CI。

### 附录框架（选型非实现）

Harbor（容器化 trial／Terminal-Bench 2）、Braintrust、**LangSmith**、Langfuse、Arize Phoenix／AX；文强调框架次要，**任务与 grader 质量**才是投资重点。

---

## 7. 与 DSH／他篇

| Anthropic | DSH（[dsh](./dsh.md)） |
|---|---|
| Outcome／世界断言 | workspace.expected、e2e 读文件 |
| Transcript | Session JSONL＋snapshot／llm-replay |
| Capability vs regression | e2e≈冒烟能力；snapshot／unit≈回归；无一等能力榜 |
| pass@k／多次 trial | 仓内无一等产品套件 |
| 读轨迹再信分 | 人审 snapshot diff |

与 [agentic-benchmark](./agentic-benchmark.md)：Anthropic 偏**产品建 eval 操作手册**；ABC 偏**公开榜严谨性审计**——二者互补（outcome／隔离／防作弊重叠）。

## 还没搞懂

1. Harbor 任务格式与本仓 snapshot manifest 的可映射度。
2. Claude Code 内部 concision／over-engineering 等 suite 是否有公开子集。
3. τ2「更好解却判失败」在本仓如何用 ignorable／世界断言表达。
