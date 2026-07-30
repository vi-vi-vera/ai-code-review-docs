# Minimal SSE Backend / Run Modeling

## 可能问法

- AI 应用前端为什么要懂一点后端闭环？
- 你怎么设计一个最小 SSE Chat 后端？
- run id 和 request id 有什么区别？
- SSE 事件怎么和前端状态同步？
- cancel / timeout / disconnect 怎么处理？
- 为什么第 9 周不做完整后端系统？

## 60 秒回答骨架

AI 应用里，前端不能只会接 mock。一个最小闭环至少要有：前端提交任务，后端创建 run，通过 SSE 推送 `message_delta / tool_status / done / error`，前端按 run id 消费事件，并在 cancel、retry、stale response 时正确收口。

我会把 Run 作为中心实体。Message、ToolCall、FileChange 都挂在 Run 下。run id 表示业务任务生命周期，用来做事件归属、cancel、retry 和 stale event 防护；request id 表示一次请求链路，用来串日志和排查问题。

后端最小实现可以先用 Node 内置 http 和内存 Map，不急着做数据库、队列、Redis。SSE handler 要设置 `text/event-stream` 响应头，创建 run，持续写 event/data，处理 client disconnect、timeout、cancel，并用结构化日志记录 requestId、runId、eventType、runStatus、errorCode、durationMs。

前端消费 SSE 时不能直接把原始 chunk 当 JSON parse，因为网络 chunk 可能是不完整的。我的做法是先用 parser 缓存文本，等完整 SSE frame 后再 parse，然后按事件类型更新 run、message、tool 状态。所有事件都先校验 run id，避免旧 run 的事件覆盖当前 UI。

## 60 秒口述版

第 9 周我做的是一个最小 AI 应用后端闭环，不是转成后端专项。核心是让前端从 mock stream 过渡到真实 SSE stream。

我会以 Run 作为一次 AI 任务的中心实体。前端提交消息后，后端创建 run，并通过 SSE 推送 `run_created`、`tool_status`、`message_delta`、`done` 或 `error`。Message、ToolCall、FileChange 都归属到同一个 run 下，所以前端消费事件时必须先看 run id，只有属于当前 active run 的事件才能写入 UI，这样可以防 stale response。

run id 和 request id 我会分开看：run id 管业务生命周期，比如 cancel、retry、message/tool/file change 归属；request id 管请求链路排查，用来串前端请求、后端日志和下游调用。

实现上我没有上来做完整 CRUD、数据库或队列，而是用最小 Node SSE server 跑通闭环。后端负责设置 SSE 响应头、写 event/data、处理 disconnect、timeout、cancel，并打印结构化日志。前端侧补了 SSE parser，先把不完整 chunk 缓存起来，等完整 frame 后再 parse，再按 `message_delta / done / error` 更新 UI。

## 口述验收通过版

一个最小 AI 任务闭环至少要有：前端提交任务，后端创建 run，通过 SSE 推送 `run_created / message_delta / tool_status / done / error`，前端按 run id 消费事件，并在 cancel、retry、stale response 时正确收口。

我会把 Run 作为中心实体。Message、ToolCall、FileChange 都挂在 Run 下。run id 表示业务任务生命周期，用来做事件归属、cancel、retry 和 stale event 防护；request id 表示一次请求链路，用来串日志和排查问题。

后端最小实现可以先用 Node 内置 http 和内存 Map，不急着做数据库、队列、Redis。SSE handler 要设置 `text/event-stream` 响应头，创建 run，持续写 event/data，处理 client disconnect、timeout、cancel，并用结构化日志记录 requestId、runId、eventType、runStatus、errorCode、durationMs。

前端消费 SSE 时不能直接把原始 chunk 当 JSON parse，因为网络 chunk 可能是不完整的。我的做法是先用 parser 缓存文本，等完整 SSE frame 后再 parse，然后按事件类型更新 run、message、tool 状态。所有事件都先校验 run id，避免旧 run 的事件覆盖当前 UI。

## 当前 Demo 证据

- `server/sse-server.mjs`
  - `POST /api/chat` 返回 `text/event-stream`。
  - 事件链路包含 `run_created -> tool_status -> message_delta -> tool_status -> message_delta -> done`。
  - 每个 event data 都带 `requestId` 和 `runId`。
  - 支持 `POST /api/runs/:id/cancel` 的最小 cancel mock。
  - 结构化日志包含 `timestamp / requestId / runId / eventType / runStatus / errorCode / durationMs`。
- `src/streamAdapter.ts`
  - `createSseParser` 缓存不完整 chunk。
  - 完整 SSE frame 后再 `JSON.parse`。
  - `startFetchSseStream` 使用 `fetch + ReadableStream + AbortController`。
- `src/App.tsx`
  - Chat 提交请求真实 `/api/chat`。
  - 收到 `run_created` 后用后端 run id 替换 optimistic run id。
  - 后续 `tool_status / message_delta / done / error` 都校验当前 run id。
  - Stop generating / cancel 会先尝试调用 `/api/runs/:id/cancel`，再 abort 当前 stream 并本地收口。
- `src/streamAdapter.test.ts`
  - 覆盖半包 SSE frame 不提前 parse。
  - 覆盖一个 network chunk 内多个 SSE frame。

## 本轮验收记录

- `npm run test`：5 个测试文件，21 条用例通过。
- `npm run build`：通过。
- `npm run lint`：通过。
- `curl /api/chat`：确认真实返回 `run_created / tool_status / message_delta / done`。
- 浏览器体验：Chat 点击 `Start review` 后，真实 SSE 内容逐步写入 assistant message。
- 前端 cancel：点击 Cancel / Stop generating 后，会显式请求后端 cancel endpoint，并把本地 run、message、tool 状态收口。

## 追问与应对

追问：为什么不用 WebSocket？

回答：这个场景主要是服务端向客户端持续推送生成结果，前端不需要高频双向通信。SSE 更简单，天然走 HTTP，适合最小闭环。后续如果需要复杂双向协作、多人编辑或实时控制，再考虑 WebSocket。

追问：为什么不直接 parse 每个 chunk？

回答：网络 chunk 和业务事件不是一回事。一个 chunk 可能只有半个 JSON，也可能包含多个事件。直接 parse 会遇到 partial JSON 问题，所以要先按 SSE frame 边界缓存和切分，再 parse `data`。

追问：后端为什么要生成 run id？

回答：run id 是业务任务标识，后端生成更接近真实系统。前端可以先用 optimistic run id 展示 loading，收到 `run_created` 后切换到后端 run id，后续事件都按这个 id 做归属和 stale 防护。

追问：cancel 后后端一定会收到吗？

回答：前端 abort stream 后，后端通常能通过 client disconnect 感知并清理资源。如果产品需要显式取消，可以再调 `POST /api/runs/:id/cancel`。最小 Demo 里先保留 cancel endpoint 和 disconnect 处理，说明边界即可。

追问：为什么第 9 周不做数据库和 Redis？

回答：第 9 周目标是打通 AI 应用全栈偏前端闭环，不是做后端专项。数据库、Redis、队列是后续可靠性和多实例演进点；当前先用内存 Map 证明实体、事件、状态、日志和错误边界。

## 不该怎么答

- 不要说“我只负责前端，后端不知道”。
- 不要把 run id 和 request id 混成一个概念。
- 不要说 SSE chunk 一来就直接 `JSON.parse`。
- 不要只讲 happy path，忽略 cancel / timeout / disconnect。
- 不要把第 9 周扩成完整后端平台。
- 不要说“日志打一下就行”，要说明结构化字段。

## 自测题

1. run id 和 request id 分别解决什么问题？
2. 一个最小 SSE handler 至少要做哪些事？
3. 为什么 Message / ToolCall / FileChange 要挂在 Run 下？
4. 前端为什么要在消费事件前校验 run id？
5. 为什么网络 chunk 不能直接当作完整 JSON？
6. cancel、timeout、disconnect 三者有什么区别？
7. 第 9 周为什么只做最小 Node SSE server？

## 本卡新增作品集证据

- `A-todos/knowledge-points/09-minimal-sse-backend-and-modeling.md`
- `A-todos/ai-code-review-workbench/server/sse-server.mjs`
- `A-todos/ai-code-review-workbench/src/streamAdapter.ts`
- `A-todos/ai-code-review-workbench/src/streamAdapter.test.ts`
- `A-todos/ai-code-review-workbench/src/App.tsx`
