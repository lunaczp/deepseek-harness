# Agentic Benchmark Checklist（ABC）：严谨性设计

| | |
|---|---|
| 状态 | 学习中（论文／清单归纳） |
| 日期 | 2026-11-30 |
| 基线 | DSH `zhp@b08c130caf` |
| 证据 | **二手**：[arXiv:2507.02825](https://arxiv.org/abs/2507.02825)、[项目站](https://uiuc-kang-lab.github.io/agentic-benchmarks/)、[ABC.md](https://github.com/uiuc-kang-lab/agentic-benchmarks/blob/main/ABC.md)、[repo](https://github.com/uiuc-kang-lab/agentic-benchmarks)；NeurIPS 2025 Datasets & Benchmarks |

> 目录 [README](./README.md)。总览 [overview](./overview.md)；本仓 [dsh](./dsh.md)；对照 [anthropic](./anthropic.md)、[langsmith](./langsmith.md)。

## 一句话

**ABC 不是跑分产品，而是审计框架：agent 榜可信当且仅当 Task Validity（能力⇔任务可解）与 Outcome Validity（成功⇔打分阳性）成立；另加 Reporting 条。作者用清单扫十余榜并量化扭曲，CVE-Bench 案例称可砍约 33% 高估。**（二手）

---

## 1. 设计目标

| 问题 | 论文主张 |
|---|---|
| 榜分被当真相 | 任务设置／奖励设计缺陷可致相对误差达 **~100%** |
| 经典 AI 清单不够 | 多选题／BLEU 级假设撑不住多步、非结构化 outcome |
| 可操作 | 把效度拆成可勾选指南；难满分时规定**如何报告瑕疵** |

定位：给**榜开发者与使用者**；互补 Anthropic 产品手册、LangSmith 平台——ABC 审的是「你测的到底是不是你以为测的」。

---

## 2. 概念：两效度＋报告

概念链（文 Fig.1）：目标能力 ↔ **任务成功** ↔ **评测阳性**。

| 条件 | 定义 | 失败例（文） |
|---|---|---|
| **Task Validity** | 任务可解 **当且仅当** 具备目标能力 | τ-bench：空回复在「故意不可能」题上算成功；平凡 agent ~38% |
| **Outcome Validity** | 打分／测例 **正确指示** 是否真解决 | SWE-bench-Verified：测例不足，错补丁仍过；榜位可错 |

Agent 榜相对传统榜的两难：

1. **复杂任务设置**：环境＋工具＋状态，易串态、偷看 GT、API 抖动。
2. **非结构化 outcome**：文本／补丁／文件编辑——匹配与测试易假阳／假阴。

**Benchmark Reporting**：开源、harness、防污染、更新、构念说明、瑕疵缓解与统计／基线——在无法完美效度时仍可读。

---

## 3. 实现物：清单结构

权威条目见上游 [ABC.md](https://github.com/uiuc-kang-lab/agentic-benchmarks/blob/main/ABC.md)（编号以该文件为准；论文附录略有 O./T./R. 记法）。

### I. Outcome Validity（按打分机制分桶）

| 桶 | 要点（压缩） |
|---|---|
| 整串／子串匹配 | 语义等价、冗余词；否定词；防枚举全答案；GT 够复杂防猜 |
| LLM-as-judge | 有准确／自洽／人一致性证据；抗对抗与 reward hacking |
| 单测／E2E | 人审或客观质量（覆盖率等）；E2E 覆盖相关路径、抑 flaky |
| Fuzz | 边角、输入族覆盖、输入须能影响输出 |
| State matching | 成功可达态全集；相关＋无关态；态空间防trivial 改 |
| Answer／Quality | 格式在题面；降随机猜中；质量分防刷分 |

### II. Challenge／Task Validity

| 域 | 要点 |
|---|---|
| Tool | 版本钉死；API 可达；不可达时终止／显式处理 |
| Environment | **试次间清残留**；与 GT **隔离**；环境可复现／冻结（慎依赖活站） |
| Implementation | GT 正确；题可解；**Oracle solver**；无「不解题却满分」漏洞 |

### III. Benchmark Reporting

透明（开源／harness／防污染／更新／构念／评测对象）→ 瑕疵缓解（步骤、定性、定量）→ 解释（CI、解读指南、人类／平凡 agent 基线）。

站点建议实践摘要：过程指标叠 outcome；可复现地标定 LLM judge（如 AlignEval）；导航类尽量 **frozen** 站点。

---

## 4. 评估实践与量化（论文／站）

方法：从顶会／大厂引用的 agent 榜中收 ~17；清单评估 10 个开源代表；不满足记 0，满足记 1；对发现问题设计实验量化。

站点公开分表示意（Overall 等为清单覆盖率，**非**模型能力分）：

| Benchmark | Outcome | Task | Reporting | Overall（站） |
|---|---|---|---|---|
| MLE-Bench | 100 | 90 | 92.3 | 94.1 |
| CyBench | 100 | 100 | 69.2 | 89.7 |
| GAIA | 100 | 60 | 53.8 | 71.3 |
| τ-Bench | 50 | 100 | 46.2 | 65.4 |
| OSWorld | 66.7 | 80 | 46.2 | 64.3 |
| SWE-Bench-Lancer | 50 | 80 | 53.8 | 61.3 |
| SWE-Bench-Verified | 50 | 100 | 30.8 | 60.3 |
| Bird-Bench | 50 | 60 | 46.2 | 52.1 |
| WebArena | 50 | 40 | 46.2 | 45.4 |
| KernelBench | 0 | 80 | 53.8 | 44.6 |

文中另举：SWE-Lancer 可不解题得满分；KernelBench fuzz 不足绝对高估 ~31%；WebArena 字符串问题绝对高估 ~5.2%；对 **CVE-Bench** 应用 ABC 后高估降 **~33%**（专家确认）。

配套：持续更新站＋GitHub；欢迎对现有榜勾清单、交 exploit／修复。

---

## 5. 与 Anthropic／LangSmith／DSH

| | ABC | Anthropic | LangSmith | DSH |
|---|---|---|---|---|
| 角色 | 榜／任务**效度审计** | 产品建 eval 手册 | 实验与观测**平台** | harness **回归**为主 |
| Outcome | 按机制细拆假阳阴 | 强调验世界、少锁路径 | 支持 code／judge；不保证效度 | workspace.expected／e2e |
| Task／隔离 | 清态、隔离 GT、Oracle | 干净 trial、防翻 git | Dataset 版本／并发自管 | 测例自管资源；无 Oracle 产品 |
| 报告 | CI、平凡基线、瑕疵定量 | 读 transcript、防饱和 | Experiment 对比 UI | CI 门＋snapshot diff |
| 多次 trial | Reporting 要统计意识 | pass@k／pass^k | `num_repetitions` | 无一等能力 suite |

对本仓启示（推断，标弱）：

- 引入开放能力 suite 时，先用 ABC 过 **outcome／task／reporting**，再谈分数。
- `workspace.expected` 要问：是否覆盖无关态、是否可被 trivial 改文件骗过。
- LLM judge（若加）须单独标定，并写进报告——对齐 I.c。
- [04](../04-self-evolving-agent.md)「评测在 TCB」与 ABC「agent 不可碰 GT／不可改评分」同向。

## 还没搞懂

1. 十榜清单打分细则与附录 D 逐项表（需精读 PDF 附录）。
2. CVE-Bench 33% 修正的具体 grader／环境改动清单。
3. 本仓 `benchmarks/` 性能门是否应单开「非 agentic-task」声明以免与 ABC 评对象混淆。
