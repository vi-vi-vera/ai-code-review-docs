# 面试卡缺口索引

> 用途：只追踪“已沉淀 / 本周待沉淀 / 后续周沉淀”，不在这里展开讲课。

## 已沉淀

| 编号 | 主题 | 覆盖能力 | 对应证据 |
|---|---|---|---|
| [01](./01-complex-react-page-split.md) | [复杂 React 页面如何拆分](./01-complex-react-page-split.md) | 组件边界、容器/展示组件、AI Agent 页面骨架 | `ai-code-review-workbench` 三栏骨架 |
| [02](./02-agent-run-state-and-message-state.md) | [Agent Run 顶层状态与 Message 状态上移](./02-agent-run-state-and-message-state.md) | React 状态放置、run 状态、stale response 意识 | `RunStatusBadge`、Chat submit、mock assistant 回复 |
| [03](./03-qpilot-agent-page-state-split.md) | [QPilot Code Agent：复杂 Agent 页面如何拆分状态和组件](./03-qpilot-agent-page-state-split.md) | 真实项目故事、Agent UI、SSE / ToolDetail / Preview 链路理解 | QPilot 本地证据；个人职责：bug 修复、预览逻辑优化、skills 模块 |
| [04](./04-react-hooks-effect-boundary.md) | [React Hooks 与 Effect 边界](./04-react-hooks-effect-boundary.md) | hook/state 区别、事件 handler、effect 边界、自定义 hook | `useToggle`、Toast 显隐、Chat submit handler |
| [05](./05-typescript-data-modeling.md) | [TypeScript 数据建模](./05-typescript-data-modeling.md) | 联合类型、实体建模、原始状态与派生状态 | `Run`、`RunViewState`、`getRunViewState` |
| [08](./08-ai-coding-review-record.md) | [AI Coding 协作开发复盘](./08-ai-coding-review-record.md) | AI 协作纪律、人工审查、验收意识 | Demo 骨架、基础组件、手写题、面试卡沉淀 |
| [09](./09-state-machine-and-stale-response.md) | [状态机与 Stale Response 防护](./09-state-machine-and-stale-response.md) | run 状态机、cancel/retry、旧响应防护 | `activeRun`、`activeRunRef`、`handleCancelRun`、`handleRetryRun` |
| [10](./10-qpilot-1min-story.md) | [QPilot Code Agent 1 分钟项目故事初稿](./10-qpilot-1min-story.md) | 真实项目表达、职责边界、Agent 项目故事 | QPilot 本地证据；用户确认的个人参与模块 |
| [11](./11-sse-streaming-chat-abort.md) | [SSE / 流式 Chat / AbortController](./11-sse-streaming-chat-abort.md) | 流式输出、停止生成、错误态、stream adapter、fetch stream 草稿、stale chunk 防护 | `streamAdapter.ts`、`startFetchTextStream`、`mockAssistantChunks`、`startMockAssistantStream`、`handleStopGenerating`、`handleFailStream` |
| [12](./12-week1-week2-interview-knowledge-map.md) | [第 1-2 周知识点面试版：复杂页面、状态建模与竞态](./12-week1-week2-interview-knowledge-map.md) | 复杂页面拆分、状态放置、状态机、竞态防护 | `App.tsx`、`types.ts`、`runViewState.ts`、`runStateMachine.ts` |
| [13](./13-jd-screening-template.md) | [JD 5 分钟筛选模板](./13-jd-screening-template.md) | 岗位筛选、投递判断、简历证据选择 | AI 产品型前端 / AI 应用全栈偏前端目标 |
| [14](./14-tool-timeline-ai-product-ux.md) | [Tool Timeline 与 AI 产品 UX](./14-tool-timeline-ai-product-ux.md) | 过程透明、渐进披露、状态文案、failed/skipped 区分、用户掌控感 | `ToolTimeline.tsx`、`ToolCall` 文案字段、Timeline 展开/折叠 |
| [15](./15-structured-output-tool-calling-golden-cases.md) | [Structured Output / Tool Calling / Golden Cases](./15-structured-output-tool-calling-golden-cases.md) | prompt 约束、结构化输出、tool schema、partial JSON、golden cases | `StructuredReviewOutput`、`ReviewFinding`、`goldenCases.ts`、Diff Preview structured findings |
| [16](./16-llm-output-safety-and-confirmation.md) | [LLM Output Safety / Confirmation](./16-llm-output-safety-and-confirmation.md) | LLM 输出不可信、sanitize、XSS、prompt injection、敏感操作确认、权限边界 | `llmSafety.ts`、`llmSafety.test.ts`、`LlmSafetyPanel.tsx`、Chat safety panel |
| [17](./17-diff-preview-state-sync.md) | [Diff / Preview State Sync](./17-diff-preview-state-sync.md) | FileChange 建模、文件树/diff/preview 联动、preview version 竞态防护、iframe 边界 | `DiffPreview.tsx`、`ActivePreview`、mock iframe、preview version |
| [18](./18-testing-stream-and-performance.md) | [Testing Stream / Performance Review](./18-testing-stream-and-performance.md) | stream adapter 测试、abort 边界、状态机/validator/parser 测试、性能复盘口径 | `streamAdapter.test.ts`、`runStateMachine.test.ts`、`previewMessage.test.ts` |

## 第 1 周待沉淀

| 优先级 | 主题 | 为什么要补 | 建议产物 |
|---|---|---|---|
| P1 | CSS Grid / Flex / 响应式布局 | 三栏骨架已用到，能对应页面实现 | [06-css-layout-responsive.md](./06-css-layout-responsive.md) |
| P1 | 基础组件手写：Toast / Tabs / Modal | 第 1 周验收要求恢复手感 | [07-basic-component-handwriting.md](./07-basic-component-handwriting.md) |
| P2 | JS 事件循环 / Promise | 手写题与基础面试高频 | 先做题，后沉淀卡 |
| P2 | 闭包 / 原型 / this | 基础恢复项 | 先做题，后沉淀卡 |

## 后续周沉淀

| 周次 | 主题 | 触发条件 | 建议产物 |
|---|---|---|---|
| 第 2 周 | run 状态机与竞态 | 实现 cancel / retry mock 后 | 状态机设计卡、系统设计笔记 |
| 第 3 周 | SSE / fetch stream / AbortController | 已接入 mock chunks、Stop generating、stream error mock、stream adapter、最小 fetch stream adapter 草稿 | SSE 面试卡、流式解析卡 |
| 第 4 周 | Tool call UI 与 AI 产品 UX | Timeline 状态丰富后 | Tool Timeline 设计卡、状态文案表 |
| 第 5 周 | Prompt / tool calling / structured output | review schema 和 golden cases 完成后 | 结构化输出卡、golden cases 说明 |
| 第 6 周 | LLM 输出安全 | 已完成 malicious markdown sanitize mock 后 | [16 LLM 输出安全卡](./16-llm-output-safety-and-confirmation.md)、后续可补安全检查清单 |
| 第 7 周 | File diff / iframe preview / postMessage | 已完成 diff + preview 联动后 | [17 Diff / Preview State Sync](./17-diff-preview-state-sync.md)，后续可补 postMessage 安全卡 |
| 第 8 周 | mock SSE 测试与性能复盘 | 已补 stream adapter 关键测试后 | [18 Testing Stream / Performance Review](./18-testing-stream-and-performance.md)，后续补性能复盘 |
| 第 9-10 周 | 最小 SSE 后端与排查 | 接最小后端和部署说明后 | 后端闭环卡、排查手册 |
| 第 11-12 周 | 系统设计与项目故事 | Demo v2 可演示后 | 5 道系统设计稿、项目 1/3/8 分钟稿 |

## 使用规则

- 每次新增 Demo 增量后，只补 1-2 张最相关的卡。
- 不为了补知识点而开第二个 Demo。
- 没有 Demo 或真实项目证据支撑的知识点，先标为待补，不硬写长文。
- 项目经历必须区分“项目具备能力”和“我个人负责能力”。
