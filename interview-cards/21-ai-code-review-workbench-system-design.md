# AI Code Review Workbench System Design

## 可能问法

- 设计一个 AI Code Review 工作台。
- 设计一个 Chat + Tool Timeline + File Diff + Preview 系统。
- 你这个作品集 Demo 的系统架构是什么？
- AI Agent 工作台前端怎么设计状态和数据流？
- 你如何处理流式输出、工具调用、文件变更和预览联动？
- 这个 Demo 和生产系统的边界在哪里？

## 60 秒回答骨架

我会把它设计成一个面向开发者的 AI Code Review 工作台。用户提交 review 请求后，系统创建一次 `Run`，通过 SSE 流式返回 assistant message、tool status、structured findings、done/error。前端用 Chat 展示流式消息，用 Tool Timeline 展示 AI 正在做什么，用 Diff Preview 展示文件变更和结构化 findings，并支持 apply/reject/cancel/retry。

数据模型上，我会以 `Run` 为中心。`Message`、`ToolCall`、`FileChange` 都挂在 `Run` 下，`PreviewState` 独立维护，因为 run done 不代表 preview ready。状态上用显式 run status 和 message status，`canCancel / canRetry` 这类值从状态派生，避免多个 boolean 导致不一致。

协议上当前选择 SSE，因为主要是服务端向前端单向推送生成结果，比 WebSocket 更简单。前端不能直接 parse network chunk，而是用 SSE parser 缓存完整 frame 后再 parse，并且所有事件先校验 run id，防止 stale response。

安全上，LLM 输出要 sanitize，敏感操作要 confirm，但真正权限由后端校验；preview iframe 和 postMessage 要校验 origin、source、type、payload、previewId。性能和质量上，重点关注长消息、长 diff、状态机、parser、validator、排查链路。当前 Demo 用最小 Node backend 和内存 Map 证明闭环，生产会补数据库、权限、event buffer、监控和真实部署。

## 3 分钟回答版

我会先明确目标和非目标。目标是做一个面向开发者的 AI Code Review 工作台，让用户提交 review 后能看到 AI 的流式分析、tool 执行过程、结构化 findings、文件 diff 和 preview，并支持 apply、reject、cancel、retry。非目标是不做完整 IDE、不做真实模型训练、不做完整后端平台和完整权限系统。

核心流程是：用户提交 review 请求，前端先创建 optimistic run，请求 `/api/chat`；后端创建真实 run，并通过 SSE 推送 `run_created`。前端收到后切换到后端 run id，后续继续消费 `tool_status / message_delta / done / error`。Chat 负责展示流式 assistant message，Tool Timeline 展示工具调用过程，Diff Preview 展示文件建议、结构化 findings 和 preview。用户可以确认 apply、reject、cancel 或 retry，出问题时用 requestId/runId 排查。

数据模型上，我会以 `Run` 作为中心实体。`Message` 表示对话，`ToolCall` 表示工具执行过程，`FileChange` 表示文件变更建议，`ReviewFinding` 表示结构化 review 结果。`PreviewState` 独立于 run，因为 AI 任务 done 不代表 preview ready，用户 apply 文件后 preview 也可能需要 refresh。

状态上，run 有 `idle / running / tooling / failed / cancelled / done`，message 有 `streaming / done / error`。`canCancel / canRetry` 从 run.status 派生，避免状态重复。所有异步事件都先校验 run id，cancel/retry 后旧 chunk 不能继续写 UI。

协议上当前选择 SSE，因为这个场景主要是服务端向前端单向推送生成结果，SSE 更简单，也适合 Demo 闭环。前端不能把 network chunk 直接 JSON.parse，因为一个 chunk 可能是不完整 frame，也可能包含多个 frame，所以需要 SSE parser。

安全上，LLM 输出当外部输入处理，渲染前 sanitize；apply 文件这类敏感操作需要 confirm，但后端仍然要做权限校验。preview 如果用 iframe 和 postMessage，要校验 origin、source、type、payload 和 previewId，避免旧 iframe 或恶意消息污染状态。

质量上，测试优先覆盖状态机、stream abort、SSE parser、structured parser、postMessage validator 和 sanitize。性能上重点关注长消息、长日志、长 diff，当前 Demo 做了 MessageList memo、Timeline 折叠和 selected file diff，后续可以做虚拟列表和 chunk batching。排查上通过 README、health endpoint、SSE curl、requestId/runId 串起浏览器、后端日志和 run 状态。

## 5 分钟回答版

这是一个面向开发者的 AI Code Review 工作台。目标是让用户提交 review 请求后，能看到 AI 的流式分析、工具执行过程、结构化 findings、文件 diff 和 preview，并对文件修改进行 apply、reject、cancel、retry。非目标是完整 IDE、真实模型训练、完整后端平台和完整权限系统。

核心流程是：用户提交 review，系统创建 run，后端通过 SSE 推送 `run_created / tool_status / message_delta / done / error`。前端用 Chat 展示流式消息，用 Tool Timeline 展示工具过程，用 Diff Preview 展示文件变更和结构化 findings。用户可以确认 apply、reject、cancel 或 retry，出问题时可以用 requestId/runId 排查。

数据模型上，我会以 `Run` 为中心。`Run` 表示一次 AI 任务；`Message` 表示用户、assistant、tool 消息；`ToolCall` 表示工具执行过程；`FileChange` 表示文件变更建议；`ReviewFinding` 表示结构化 review 结果；`PreviewState` 独立维护，因为 run done 不代表 preview ready。状态上用显式 run status 和 message status，派生 canCancel/canRetry，避免多个 boolean 表达互斥状态。

协议上当前用 SSE，因为主要是服务端向前端单向推送生成结果，比 WebSocket 更简单。前端不能直接 parse network chunk，而是用 SSE parser 缓存完整 frame 后再 parse，并且所有事件都先校验 run id，避免 stale response。cancel 和 retry 也围绕 run id 收口，retry 会产生新 run，旧 run 的事件不能写入新 UI。

安全上，LLM 输出按外部输入处理，需要 sanitize；敏感操作要用户 confirm，但真正权限由后端校验；preview iframe 和 postMessage 要校验 origin、source、type、payload、previewId。性能上，长消息、长日志、长 diff 是风险点，当前先用 MessageList memo、diff selected file、Timeline 折叠，后续可做虚拟列表和 chunk batching。

测试上，我优先测状态机、parser、validator、sanitize 和 stream abort，而不是测试模型具体输出。排查上，README 提供本地启动、health check、SSE curl、页面打不开、AI 转圈、SSE 断线 checklist。当前 Demo 使用最小 Node backend 和内存 Map 证明闭环，生产会继续补数据库、权限、event buffer、Redis、监控和真实部署。

## 口述验收通过版

我会先把它定义成一个 AI Agent 类工作台。用户提交 review 任务后，系统创建一次 `Run`，通过 SSE 流式返回 assistant message、tool status、structured finding、done/error。前端用 Chat 展示对话，用 Tool Timeline 展示 AI 正在做什么，用 Diff Preview 展示文件级修改和结构化 findings，并提供 apply、reject、cancel、retry。

非目标是完整 IDE、真实模型训练、完整后端平台和完整权限系统。当前目标是证明 AI 产品前端的核心闭环：流式输出、工具过程可见、文件变更可确认、状态能收口、问题能排查。

数据模型上，我会以 `Run` 为中心。`Message`、`ToolCall`、`FileChange` 都挂在 `Run` 下，`ReviewFinding` 表示结构化 review 结果。`PreviewState` 独立出来，因为 run done 不代表 preview ready，用户 apply 文件后 run 不一定重跑，但 preview 可能需要 refresh。状态上用显式 run status，比如 running、tooling、failed、cancelled、done；message 用 streaming、done、error；`canCancel / canRetry` 这类能力从状态派生，避免多个 boolean 导致互斥状态混乱。

协议上我会用 SSE，因为当前主要是服务端向前端单向推送生成结果。事件包括 `run_created / tool_status / message_delta / done / error`。前端不能直接 parse network chunk，而是用 parser 等完整 SSE frame 后再 parse。所有事件都带 run id，前端消费前先校验，cancel/retry 后旧事件不能写进新 run，避免 stale response。

质量上，我会处理几个边界：LLM 输出要 sanitize；敏感操作要 confirm，但真正权限由后端校验；iframe preview/postMessage 要校验 origin、source、type、payload 和 previewId；长消息、长日志、长 diff 要考虑性能；测试优先覆盖状态机、stream abort、parser、validator、sanitize；线上排查用 requestId/runId 串浏览器 Network、SSE event 和后端日志。

当前 Demo 用最小 Node backend 和内存 Map 打通闭环。生产会继续补数据库、项目权限、event buffer、真实 sandbox、Redis、监控和部署配置。

## 系统结构

```text
User
  -> Chat composer
  -> /api/chat
  -> Run
  -> SSE events
       -> Chat messages
       -> Tool Timeline
       -> Diff / Findings
       -> Preview state
  -> apply / reject / cancel / retry
  -> requestId / runId debugging
```

## 核心模型

```text
Run
  -> Message[]
  -> ToolCall[]
  -> FileChange[]
  -> ReviewFinding[]

PreviewState
  -> independent from Run
```

核心判断：

- `Run` 管 AI 任务生命周期。
- `Message` 管对话内容。
- `ToolCall` 管工具执行可见性。
- `FileChange` 管文件变更实体。
- `PreviewState` 管产物预览生命周期。

## 状态机

```text
idle -> running -> tooling -> done
running/tooling -> failed
running/tooling -> cancelled
failed/cancelled -> retry(new run)
```

关键规则：

- `done / failed / cancelled` 是终态。
- retry 创建新 run id。
- cancel 后旧 chunk 不能写 UI。
- SSE event 必须校验 run id。
- `canCancel / canRetry` 从 run.status 派生。

## 协议设计

接口：

- `POST /api/chat`
- `POST /api/runs/:id/cancel`
- `GET /api/health`

SSE events：

- `run_created`
- `tool_status`
- `message_delta`
- `done`
- `error`

前端消费原则：

- network chunk 不等于业务事件。
- 先按 SSE frame 边界切分。
- 完整 frame 后再 parse。
- 所有 event data 都带 run id。
- 旧 run 事件直接丢弃。

## 安全设计

LLM 输出：

- 不可信。
- 渲染前 sanitize。
- 不直接当 HTML 执行。

敏感操作：

- 前端 confirm 展示文件、类型、风险、回滚提示。
- 后端做真实权限校验。

Preview：

- iframe sandbox。
- postMessage 校验 `origin / source / type / payload / previewId`。

## 性能设计

高风险：

- streaming 高频更新。
- 长消息。
- 长日志。
- 长 diff。
- Timeline 项过多。

当前 Demo：

- `MessageList / MessageItem` memo。
- Timeline 展开/折叠。
- Diff 只展示 selected file。

后续：

- chunk batching。
- virtual list。
- long diff folding。
- React Profiler 验证。

## 测试与排查

测试重点：

- run state machine。
- stream abort。
- SSE parser。
- structured parser。
- postMessage validator。
- sanitize。

排查重点：

- `/api/health` 看后端是否活着。
- `/api/chat` 看 SSE 是否建立。
- requestId 查请求链路。
- runId 查 AI 任务生命周期。
- logs 查单次问题。
- metrics 看错误率、超时率、P95/P99。
- trace 串前端、后端、模型、工具。

## Trade-off

### SSE vs WebSocket

当前选 SSE。

原因：

- 服务端到前端单向推送为主。
- 简单。
- HTTP 友好。
- Demo 易闭环。

WebSocket 更适合：

- 高频双向协作。
- 多人实时编辑。
- 复杂实时控制。

### 内存 Map vs 数据库

当前选内存 Map。

原因：

- 先证明最小 run/event/cancel/log 闭环。
- 不把第 9/10 周扩成后端专项。

生产演进：

- 数据库存 run/message/tool/file。
- Redis 做 event buffer、rate limit、cancel flag。
- worker 处理真实 tool/model。

### Mock Preview vs Real Sandbox

当前选 mock preview。

原因：

- 先证明 diff、preview、postMessage、version 防护。

生产演进：

- 独立 sandbox。
- 真实构建预览服务。
- 权限隔离。
- 资源限制。

## 当前 Demo 证据

- `A-todos/demo-design-notes/05-ai-code-review-workbench-system-design.md`
- `A-todos/ai-code-review-workbench/README.md`
- `A-todos/ai-code-review-workbench/src/App.tsx`
- `A-todos/ai-code-review-workbench/src/types.ts`
- `A-todos/ai-code-review-workbench/src/runStateMachine.ts`
- `A-todos/ai-code-review-workbench/src/streamAdapter.ts`
- `A-todos/ai-code-review-workbench/src/previewMessage.ts`
- `A-todos/ai-code-review-workbench/src/llmSafety.ts`
- `A-todos/ai-code-review-workbench/server/sse-server.mjs`
- `A-todos/knowledge-points/11-system-design-and-project-story.md`

## 追问与应对

追问：为什么 Run 是中心实体？

回答：因为一次 AI review 任务会产生 message、tool call、file change、finding 和 preview 变化。Run 能把这些产物归属到同一个任务下，也能支持 cancel、retry、stale response 防护和排查。

追问：PreviewState 为什么独立？

回答：run 表示 AI 任务生命周期，preview 表示产物预览生命周期。run done 不代表 preview ready，用户 apply 文件后 run 不一定重跑，但 preview 可能需要 refresh。

追问：如果旧 SSE 事件晚到了怎么办？

回答：所有事件都带 run id。前端消费前校验 run id，只接受当前 active run 的事件；cancel/retry 后旧 run 的 chunk、done、error 都不能写入当前 UI。

追问：为什么不是完整后端？

回答：当前作品集目标是 AI 产品型前端系统设计，不是后端专项。最小 Node backend 用来证明 SSE、run id、cancel、日志字段和排查闭环；生产会补数据库、权限、队列、Redis 和监控。

追问：这个 Demo 最大的技术风险是什么？

回答：异步状态一致性和安全边界。流式事件、cancel/retry、tool status、preview message 都可能晚到或乱序；LLM 输出和敏感操作也不能默认可信。所以要用 run id、preview id、状态机、validator、sanitize 和 confirm 来收口。

追问：怎么证明质量？

回答：我优先测状态边界和协议边界：run state machine、stream abort、SSE parser、structured stream parser、postMessage validator、sanitize。因为 AI 输出本身不稳定，不适合作为单测断言。

## 不该怎么答

- 不要一上来列组件。
- 不要只讲 Chat。
- 不要忽略 run id / request id。
- 不要只讲 happy path。
- 不要把 mock preview 说成真实 sandbox。
- 不要把前端 confirm 说成权限控制。
- 不要把 README checklist 说成完整监控。
- 不要说“用了 SSE”但讲不出 SSE event 和 stale 防护。
- 不要说“加 memo 优化性能”但讲不出长消息/长 diff 风险。

## 自测题

1. 这个系统的目标和非目标是什么？
2. 用户核心流程怎么讲？
3. Run 为什么是中心实体？
4. PreviewState 为什么独立于 Run？
5. SSE event 有哪些？
6. 为什么 network chunk 不能直接 parse？
7. cancel/retry 后如何防旧响应污染？
8. LLM 输出安全怎么处理？
9. postMessage 要校验哪些字段？
10. 这个 Demo 的生产演进方向有哪些？
