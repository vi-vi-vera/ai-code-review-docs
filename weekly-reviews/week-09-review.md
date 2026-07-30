# 第 9 周复盘：最小 SSE 后端与后端建模

## 本周结论

第 9 周不是失败周。

本周完成了一个关键转折：Demo 从纯前端 mock stream，进入了真实最小 SSE 后端闭环。前端提交 Chat 后，后端创建 run，通过 SSE 推送 `run_created / tool_status / message_delta / done`，前端按 run id 消费事件并做 stale event 防护。

这一周的核心收获是：AI 产品型前端不能只会写 UI，也要能讲清最小后端闭环。重点不是做完整后端平台，而是理解 Run 中心实体、SSE 事件协议、request id / run id、cancel / timeout / disconnect、错误码和结构化日志。

## 本周 Demo 增量

- 新增最小 Node SSE server：
  - `server/sse-server.mjs`
  - 使用 Node 内置 `http`。
  - 使用内存 Map 管理 runs。
  - 不引入数据库、队列、Redis 或完整后端框架。
- 新增 `npm run dev:server`。
- `POST /api/chat` 返回 `text/event-stream`。
- SSE 事件链路：
  - `run_created`
  - `tool_status`
  - `message_delta`
  - `tool_status`
  - `message_delta`
  - `done`
- 每个 SSE event data 都携带：
  - `requestId`
  - `runId`
- 后端日志记录：
  - `timestamp`
  - `requestId`
  - `runId`
  - `eventType`
  - `runStatus`
  - `errorCode`
  - `durationMs`
- 前端 Chat 接入真实 `/api/chat`。
- 前端收到 `run_created` 后，用后端 run id 替换 optimistic run id。
- 前端消费 `tool_status / message_delta / done / error` 前先校验 run id。
- 新增 SSE parser：
  - 缓存不完整 chunk。
  - 等完整 SSE frame 后再 `JSON.parse`。
  - 支持一个 network chunk 内多个 SSE frame。
- 新增 `POST /api/runs/:id/cancel` 最小 cancel endpoint。
- 前端 Cancel / Stop generating 会先尝试请求 cancel endpoint，再 abort stream 并本地收口。

## 本周面试证据

- `A-todos/knowledge-points/09-minimal-sse-backend-and-modeling.md`
- `A-todos/interview-cards/19-minimal-sse-backend-and-modeling.md`
- `A-todos/learning-progress.md` 第 9 周记录
- `A-todos/ai-code-review-workbench/server/sse-server.mjs`
- `A-todos/ai-code-review-workbench/src/App.tsx`
- `A-todos/ai-code-review-workbench/src/streamAdapter.ts`
- `A-todos/ai-code-review-workbench/src/streamAdapter.test.ts`
- `A-todos/ai-code-review-workbench/package.json`

## 本周验收

- 第 9 周纯知识文档：通过。
- 前置知识口头验收：通过。
  - run id 是业务任务标识。
  - request id 是请求链路标识。
  - Run 是 Message / ToolCall / FileChange 的中心实体。
  - 第 9 周目标是最小闭环，不是转后端专项。
- 最小 SSE 后端：通过。
- 前端真实 SSE 接入：通过。
- SSE parser：通过。
- cancel endpoint 最小接入：通过。
- 第 9 周 60 秒口述验收：通过。
- 第 19 面试卡：通过。
- 验证命令：
  - `npm run test`：5 个测试文件 / 21 条用例通过。
  - `npm run build`：通过。
  - `npm run lint`：通过。
  - `curl /api/chat`：确认真实返回 SSE 事件。

## 口述验收定稿

一个最小 AI 任务闭环至少要有：前端提交任务，后端创建 run，通过 SSE 推送 `run_created / message_delta / tool_status / done / error`，前端按 run id 消费事件，并在 cancel、retry、stale response 时正确收口。

我会把 Run 作为中心实体。Message、ToolCall、FileChange 都挂在 Run 下。run id 表示业务任务生命周期，用来做事件归属、cancel、retry 和 stale event 防护；request id 表示一次请求链路，用来串日志和排查问题。

后端最小实现可以先用 Node 内置 http 和内存 Map，不急着做数据库、队列、Redis。SSE handler 要设置 `text/event-stream` 响应头，创建 run，持续写 event/data，处理 client disconnect、timeout、cancel，并用结构化日志记录 requestId、runId、eventType、runStatus、errorCode、durationMs。

前端消费 SSE 时不能直接把原始 chunk 当 JSON parse，因为网络 chunk 可能是不完整的。我的做法是先用 parser 缓存文本，等完整 SSE frame 后再 parse，然后按事件类型更新 run、message、tool 状态。所有事件都先校验 run id，避免旧 run 的事件覆盖当前 UI。

## 是否跑偏

没有。

- 没有扩成完整后端 CRUD。
- 没有做数据库迁移。
- 没有做队列平台。
- 没有做 Redis 实现。
- 没有做完整权限平台。
- 没有把 mock SSE server 包装成生产后端。
- 没有脱离主 Demo 另开作品集项目。

这一周的边界守住了：只做 AI 应用全栈偏前端所需的最小后端闭环。

## 仍有缺口

- 后端仍是内存 Map，不是真实持久化。
- Tool calling 仍是 mock event，不是真实工具执行。
- cancel endpoint 是 best-effort 接入，还没有服务端主动推 `cancelled` 事件。
- timeout 只有最小分支，没有完整超时策略。
- 没有 event buffer 和断线恢复。
- 没有认证、项目权限和后端鉴权。
- 没有 Nginx / 部署环境下的 SSE buffering 验证。
- 没有生产级日志平台、trace 或 dashboard。
- 没有 Redis 多实例协作实现。

## 本周真正掌握的知识点

- SSE 是服务端向前端持续推送事件的最小方案，适合 AI stream 场景。
- 网络 chunk 不等于业务事件，不能直接 parse。
- parser 要先处理 frame 边界，再处理 JSON data。
- run id 管业务生命周期，request id 管排查链路。
- Run 是 AI 任务中心实体，Message / ToolCall / FileChange 都应归属到 Run。
- 前端消费流式事件时必须做 stale event 防护。
- cancel、timeout、disconnect 是三个不同问题。
- 结构化日志比自然语言日志更适合排查 AI 应用链路。
- 最小后端闭环可以用内存 Map 证明设计，不必一开始就上数据库和 Redis。

## 第 10 周第一件事

进入第 10 周：部署、监控与排查。

按当前规则，先生成纯知识文档：

`A-todos/knowledge-points/10-deployment-monitoring-debugging.md`

第 10 周第一步要先理解：

- Demo 如何一键本地跑。
- 页面打不开怎么查。
- AI 一直转圈怎么查。
- SSE 断线怎么查。
- Nginx buffering 为什么会影响 SSE。
- 前端 sourcemap / build / env 怎么排查。
- request id / run id 如何串日志。
- P95 / P99、错误率、超时率这类指标怎么口述。
- Redis 在 event buffer、rate limit、distributed lock、session cache 中的使用场景。

边界提醒：

> 第 10 周目标是能回答“AI 一直转圈怎么查，SSE 断了怎么查”。保一键跑、部署说明和排查手册，不扩成完整监控平台。

验收优先级：

- 先补第 10 周纯知识文档。
- 再补一键本地跑说明。
- 再写三类排查手册：
  - 页面打不开。
  - AI 一直转圈。
  - SSE 断线。
- 再补生产排查面试卡。
