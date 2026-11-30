# 记忆/

本目录梳理 DSH 里 Agent「记忆」如何落地：工作窗口、会话账本、结构化投影、指令惯例、跨会话 MCP、Host 全局态。不占用 `zhp/` 流水编号。

| 文件 | 内容 |
|---|---|
| [overview.md](./overview.md) | 总览：设计原则、口语层→本仓映射、取舍、与长程／goal 边界 |
| [compare-oss.md](./compare-oss.md) | 开源对照：Mem0／Letta／LangGraph／OpenHands／Graphiti vs DSH |
| [langgraph-mem0.md](./langgraph-mem0.md) | LangGraph 原语 vs Mem0；是否结合、职责边界 |
| [langgraph-checkpointer.md](./langgraph-checkpointer.md) | Checkpointer：thread／super-step／pending writes／Saver |

相关主线笔记（事实仍归各篇）：[12](../12-session-implementation.md) Session、[14](../14-prompt-assembly.md) 提示词组装、[16](../16-compaction.md) 压缩、[36](../36-goal.md)／[长程任务](../长程任务/) goal、[45](../45-storage.md) storage、[47](../47-settings.md) settings；用户指南 [mcp-memory](../../docs/user/guide/mcp-memory.zh.md)；context 组 [packages/context](../../packages/context/README.zh.md)。
