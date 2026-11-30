# eval/

本目录梳理 Agent 评测：业界结构与实践，以及本仓测试／快照／e2e／benchmarks 落点。不占用 `zhp/` 流水编号。

| 文件 | 内容 |
|---|---|
| [overview.md](./overview.md) | 业界：task／trial／grader、三类打分、最佳实践 |
| [anthropic.md](./anthropic.md) | Anthropic Demystifying evals：概念、grader、pass@k、路线图 |
| [langsmith.md](./langsmith.md) | LangSmith：Offline／Online、Dataset／Experiment、SDK、轨迹 |
| [agentic-benchmark.md](./agentic-benchmark.md) | ABC：Task／Outcome 效度、清单、十榜审计 |
| [dsh.md](./dsh.md) | 本仓：测试分层、snapshot／llm-replay、与业界缺口 |

权威：[docs/testing.md](../../docs/testing.md)、[snapshots/AGENTS.md](../../snapshots/AGENTS.md)；自演化与评测 TCB [04](../04-self-evolving-agent.md)。
