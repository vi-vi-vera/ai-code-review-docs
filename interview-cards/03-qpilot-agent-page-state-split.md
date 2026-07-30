# QPilot Code Agent：复杂 Agent 页面如何拆分状态和组件

## 证据来源

- `my-all-projects/qpilot-code/project-context.json`
- `my-all-projects/qpilot-code/interview-prep.zh.md`
- `backagent/README.md`
- `backagent-web/README.md`

## 个人职责边界

可说：

- 我深度参与了 QPilot Code Agent 的前端 Agent 体验相关模块。
- 主要包括 Git 操作面板、部署面板、预览链路、Skills 模块、预览部署代理、结构化日志与 trace 相关工作。
- 具体涉及 `GitPanel` / `GitDialog`、`DeployTabPanel`、`Preview` / `H5Preview` / `PreviewToolbar` / `PreviewLogPanel`、Skills 模块、`build-preview`、`logger`。
- 我对 SSE 驱动的 Chat / ToolDetail / Preview / file sync 协作链路有整体理解，但不把所有链路都包装成个人 owner。

熟悉但不主改：

- Chat 主流程：用户输入、assistant message、tool event、file change 如何在页面上串起来。
- SSE / Agent 消息流：前端如何消费 message / tool_use / tool_result，如何映射到 UI。
- ToolDetail / tool call 展示：工具调用状态、参数、结果、失败态如何呈现。
- File Explorer / Code Editor / Diff：文件树、代码编辑器、文件变更展示的整体协作方式。
- Checkpoint / Version History：版本恢复、diff 对比、恢复后刷新。
- MCP / Claude Agent SDK 主链路：理解工具能力如何进入 Agent，但不说自己主导。
- Sandbox / Redis / DB 权威源：理解为什么需要隔离工作区和跨 Pod 状态恢复，但不说自己主导。

不要说：

- 不要说“整个 QPilot 平台都是我负责”。
- 不要把 Claude Agent SDK 主链路、MCP catalog、Redis/DB 权威源、沙箱调度、OpenTelemetry/Langfuse 全链路建设说成个人 owner，除非后续补充明确证据。

## 可能问法

- 你做过的 AI Agent 前端复杂度体现在哪里？
- QPilot 这类 AI 编程平台页面怎么拆？
- 你的 Demo 和真实项目经验有什么关系？
- 你在 QPilot 里具体负责什么？

## 60 秒回答骨架

QPilot Code Agent 是一个企业级 AI 编程平台，前端是 React + Zustand，核心体验是把 Agent 执行过程通过 SSE 流式展示，并串起 Chat、ToolDetail、文件状态和 Preview。

我实际深度参与的是前端 Agent 体验和交付链路相关模块，包括 Git 操作面板、部署面板、预览链路、Skills 模块，也碰过预览部署代理和结构化日志 / trace。这个平台范围很大，我不会说自己负责整个项目，但我对 Agent 主链路的前端协作方式比较熟悉。

我现在做 AI Code Review Workbench Demo，也是在抽象这个经验：Chat 负责输入和 assistant 回复，Tool Timeline 负责过程透明化，Diff Preview 负责代码审查结果。顶层用 run 作为主线，把 message、toolCall、fileChange、previewState 都挂在同一个 runId 下。

## 60 秒自然版

QPilot Code Agent 是一个 AI 编程工作台。它的前端复杂点不在 Chat 本身，而在一次 Agent run 会同时产生消息流、工具调用、文件变化和预览状态。

我参与比较多的是前端 Agent 体验和交付链路相关工作，包括 Git 操作、部署面板、预览链路、Skills 模块，也涉及预览部署代理和结构化日志 / trace。这个经验也影响了我现在的 Demo 设计：我把页面拆成 Chat、Tool Timeline、Diff Preview，再用 runId 和 run.status 作为顶层线索，后续接 SSE 和状态机时会比较自然。

## 3 分钟深挖

在 QPilot Code Agent 这类 AI 编程平台里，页面复杂度不只是普通 Chat。一次 Agent run 会同时产生消息流、tool call、文件变更、预览状态和部署状态。项目资料里能看到，前端主战场在 Chat 页面，包含消息流、ToolDetail、Preview、Deploy Tab 等模块；后端通过 SSE 把 Agent 执行过程推给前端，前端再按 tool_use、tool_result、文件变化等事件分片渲染。

我做当前 Demo 时，没有把所有东西塞进一个 Chat 组件，而是拆成 Chat、Tool Timeline、Diff Preview。这个拆法对应的是数据生命周期：消息流是事件流，tool call 是过程状态，文件变更和 preview 更像持久状态。它们都属于同一个 run，所以需要顶层 `run.status` 和 `runId` 来串起来。

QPilot 里也能看到类似分工，比如资料中提到 `useAgent` 更偏 SSE 订阅和消息流，`useFileSync` 更偏文件同步和编辑器状态。拆开之后，协议变化、编辑器变化、预览变化可以分别演进。

## 结合已有项目的版本

可信表达：

> 我不是整个 QPilot 平台的 owner，这个平台范围比较大，包含 Agent 执行、SSE、MCP、沙箱、部署和前端预览等多个部分。我实际深度参与的是前端 Agent 体验和交付链路相关模块，包括 Git 操作面板、部署面板、预览链路、Skills 模块，也涉及预览部署代理和结构化日志 / trace。
>
> 但因为这些工作都发生在 Agent 主流程上，所以我对整体链路也比较熟悉：用户输入后，后端通过 SSE 推送 message、tool_use、tool_result 等事件，前端再把这些事件映射到 Chat、ToolDetail、文件状态和 Preview。我的 Demo 也是基于这个经验抽象出来的，把复杂 Agent 页面拆成 Chat、Tool Timeline、Diff Preview，再用 run 作为顶层状态线索。

## 追问与应对

追问：你能说自己负责整个项目吗？

回答：我不会这么说。更准确的是我深度参与前端 Agent 体验相关模块，并熟悉整体 Agent 链路。平台级的后端沙箱、MCP、可观测性我能讲理解和协作方式，但不包装成个人 owner。

追问：你具体做过什么？

回答：可以从预览链路、Git 操作、部署面板、Skills 模块讲。预览不是简单 iframe 展示，它涉及启动、刷新、错误、HMR、postMessage 安全和并发状态；部署面板和 Git 面板则更偏交付动作和用户确认；Skills 模块涉及用户选择能力、状态管理和与 Agent run 的参数衔接。具体指标或线上结果如果需要，待用户补充对应 issue / CR / 数据。

追问：你的 Demo 和 QPilot 有什么关系？

回答：Demo 不是复制 QPilot，而是抽象其中对 AI Agent 前端有共性的部分：message 流、tool timeline、file diff、preview、run 状态机。它把真实项目经验转化成可独立演示的作品集。

## 不该怎么答

- 不要说“我负责 QPilot 全部前后端”。
- 不要编造性能指标、上线结果、事故复盘。
- 不要把项目存在的能力等同于个人负责的能力。
- 不要说当前 Demo 已经具备 QPilot 的完整 SSE / MCP / 沙箱能力。
