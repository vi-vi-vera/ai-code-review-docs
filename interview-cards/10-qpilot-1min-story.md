# QPilot Code Agent 1 分钟项目故事初稿

## 使用场景

用于回答：

- 你做过哪些 AI Agent 前端项目？
- QPilot Code Agent 里你具体负责什么？
- 你的 Demo 和真实项目经验有什么关系？

## 1 分钟回答

QPilot Code Agent 是一个企业级 AI 编程工作台。它的前端复杂点不只是 Chat，而是一次 Agent run 会同时牵动消息流、tool call、文件变化、预览和部署状态。

我实际参与比较多的是前端 Agent 体验和交付链路相关模块，包括 Git 操作面板、部署面板、Preview / H5 预览链路、Skills 模块，也涉及 build-preview 预览部署代理、结构化日志和 trace 相关排查。这个项目范围很大，所以我不会说自己负责整个 QPilot 平台；更准确的是，我深度参与了一部分核心体验模块，并熟悉 Chat、SSE、ToolDetail、文件同步、Preview 之间怎么协作。

我现在做的 AI Code Review Workbench Demo，也是从这个经验里抽象出来的：用 Chat 承接输入和 assistant 回复，用 Tool Timeline 展示 AI 正在做什么，用 Diff Preview 展示代码结果，再用 `runId` 和 `run.status` 串起状态机、取消、失败、重试和 stale response 防护。

## 可说的个人职责

- GitPanel / GitDialog：Git 操作相关体验。
- DeployTabPanel：部署面板。
- Preview / H5Preview / PreviewToolbar / PreviewLogPanel：预览链路。
- Skills 模块。
- build-preview：预览部署代理。
- logger：结构化日志和 trace 相关排查。

## 熟悉但不包装成主责

- Chat 主流程、SSE / Agent 消息流。
- ToolDetail / tool call 展示。
- File Explorer / Code Editor / Diff。
- Checkpoint / Version History。
- MCP / Claude Agent SDK 主链路。
- Sandbox / Redis / DB 权威源。

## 证据来源

- `A-todos/interview-cards/03-qpilot-agent-page-state-split.md`
- `A-todos/ai-product-frontend-12-week-plan.md`
- `docs/2026-06-09-backagent-sandbox-architecture.md`
- `docs/plans/2026-05-26-sandbox-pending-git-panel-design.md`

## 待用户补充

- 真实上线指标。
- 具体性能收益。
- 事故 / bug 复盘编号。
- CR / issue 链接。

## 不要这么说

- 不要说“整个 QPilot 都是我负责”。
- 不要编造指标或上线结果。
- 不要把项目具备的 SSE / MCP / 沙箱 / trace 能力全部说成个人 owner。
