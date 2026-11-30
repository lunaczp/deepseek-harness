# zhp/ — 学习协作约定

> 本文件是 lux 与 dsh agent 的长期协作记忆。新会话先读这里，再读 [README.md](./README.md)。
> 仓库根 `AGENTS.md` 是项目开发规则；本文件补的是"我们一起学什么、怎么学"。

## 我们在做什么

1. **主线：陪 lux 学习 dsh 源码。** 当前工作区就是 dsh 的源码仓库。学习笔记写进 `zhp/`，一个主题一篇。
2. **对照他仓 harness：** Codex → [zhp-codex/](../zhp-codex/README.md)；Claude Code → [zhp-claude/](../zhp-claude/README.md)。均不占用 `zhp/` 编号。
3. **本机构建／打包笔记：** [zhp-build/](../zhp-build/README.md)（未签名 Desktop DMG；源码 web + CUA Dev helper）。不占用 `zhp/` 编号。
4. **专题子目录：** [长程任务/](./长程任务/README.md)（goal／schedule／jobs／compaction／resume）；[记忆/](./记忆/README.md)（窗口／Session／投影／指令／MCP／Host）；[multi-agent/](./multi-agent/README.md)（协作拓扑／subagent／team）；[eval/](./eval/README.md)（业界结构；Anthropic／LangSmith／ABC；本仓测试与快照）。均不占用流水号。
5. **暂缓：可自我修改的 agent。** 设计与约束见 [04-self-evolving-agent.md](./04-self-evolving-agent.md)，目前**不作为工作内容**——不推进设计、不改实现。实现位于 `packages/experimental/evolve/`，由另一个会话负责，不要改动。

## 怎么合作

- 中文交流。**解释优先于执行**——lux 在学，不是单纯要结果。
- 编号连续：`zhp/NN-<topic>.md`；每新增一篇，同步更新 [README.md](./README.md) 索引。总览级个人总结可用醒目号（当前 **`1000`**），不占用流水号。
- 每篇固定头部：状态（学习中 / 草案 / 已核实 / 已实现）、日期与基线 commit、证据图例、一句话结论。
- 证据五级：**实测 / 源码 / 日志 / 二手 / 推断**。推断不得写成观测；不确定就标出来。
- 一个事实一个家：沙箱边界只写在 `03`，其他篇链接过去，不复制。
- 代码引用写成链接：聊天用 `packages/x.ts#L283`，文档用相对路径 `../packages/x.ts#L283`；不确定行号就只写文件名。
- **聊天里出现代码时必须带文件路径 + 行号**（Cursor 可点击跳转的 citation / `#L` 链接），方便 lux 点进源码；只贴代码块不写位置不够。文档篇内同理，能定点就定点。
- 注意：文档预览不解析本地链接（见 `05`），链接只在聊天和 GitHub 上可点。
- 每篇结尾留"还没搞懂"，下次从那里接着挖。
- **自动提交／推送**：明确要求**记录／落到 zhp** 且已改文件时，直接 `git commit`（`docs(zhp): ...`）并 `git push`（需 Node ≥24 过 pre-push）。只聊天讲解不改文件则不提交。只提交自己改的文件；不碰 `packages/experimental/evolve/` 等在途改动。

## 进度锚点

- 已完成：`00`–`52`、`13b`、`14b`、`15b`、`16b`、`17b`–`17e`、`41b`；总览总结 **`1000`**；专题 [长程任务/](./长程任务/README.md)、[记忆/](./记忆/README.md)、[multi-agent/](./multi-agent/README.md)、[eval/](./eval/README.md)（见索引）。对照目录：[zhp-codex/](../zhp-codex/README.md)、[zhp-claude/](../zhp-claude/README.md)。构建：[zhp-build/](../zhp-build/README.md)（unsigned DMG 已核实；web+CUA 机制已写、待本机复测）。
- 下一步候选：本机实测 bash / jobs / fs / LSP / PTC / web / skill / workflow / subagent / approval / permission presets / sandbox / plan / goal / schedule / webserver index-inject / Host↔Client HMR 对照 / `$events` 抓包 / combo Network 对照 / resource pin 时序 / Typert generate / 七个拆 leaf 包名单 / config-editor 与 settings 时序 / deepseek-account PlatformSession / publish set 名单 / 工具并行 / Linux scope；Cordis `_resolve`／filter／`internal/listener`（`50`）；`effectInertia`／epoch reload（`51`）；ScheduleRuntime 归类（`52`）；心智模型「脊／腺体」边界（`1000`）；长程 Goal Round jsonl／schedule 抢占／jobs wakeup（[长程任务](./长程任务/)）；记忆：session-reference／projection-cache／与 Claude memdir·Codex memories 对照（[记忆](./记忆/)）；multi-agent：Claude teams↔agent-team、Join 产品化、cold resume（[multi-agent](./multi-agent/)）；eval：e2e 覆盖缺口、能力 suite 落点、online eval↔telemetry（[eval](./eval/)）；Codex／Claude hooks↔DSH、resume／bridge／PTC（[zhp-codex](../zhp-codex/)、[zhp-claude](../zhp-claude/)）；Apple 芯片 `mac-arm64:unsigned`、web profile 是否默认挂 CUA（[zhp-build](../zhp-build/)）。
- 已知待修：`04` 的不变量措辞与状态行；`03` 的 `lsof` 结论（实测 `lsof -p` 可看到进程，只有 `ps` 被 setuid 检查拦住）。

## 环境事实

- 版本 `0.2.2-rc.1`，分支 `zhp`，web profile 由 lux 手动 `pnpm install` + `pnpm run build` 后启动，服务在 `127.0.0.1:3080`，源码启动。
- 会话日志：`~/.dsh/sessions/<workspace>/session-<id>/session.v4.jsonl.zstd`。
- 沙箱：工作区与 `/tmp` 可写；工作区之外需提权审批。
