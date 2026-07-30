# AI Code Review Workbench 系统设计初版

## 1. 产品目标

AI Code Review Workbench 是一个面向开发者的 AI Code Review 工作台。

用户提交 review 请求后，系统流式展示 assistant 分析、tool 调用过程、结构化 review findings、文件 diff 和 preview，并支持 cancel、retry、apply/reject。

这个 Demo 重点证明：

- AI Chat 流式体验。
- AI 执行过程可见。
- run/message/tool/file/preview 状态可控。
- 文件变更可 diff、可确认、可拒绝。
- LLM 输出和敏感操作有安全边界。
- 问题发生时可用 run id / request id 排查。

## 2. 非目标

当前 Demo 不做：

- 不做完整 IDE。
- 不做真实模型训练。
- 不做真实工具执行。
- 不做真实文件写入。
- 不做完整 patch apply 引擎。
- 不做完整权限平台。
- 不做完整监控平台。
- 不做完整在线 preview sandbox。
- 不做数据库、队列、Redis 实现。

这些都是生产演进方向，不是当前作品集 Demo 的主线。

## 3. 核心用户流程

```text
用户输入 review 请求
  -> 前端创建 optimistic run
  -> 请求 /api/chat
  -> 后端创建真实 run
  -> SSE 返回 run_created
  -> 前端切换到后端 run id
  -> SSE 持续推送 tool_status / message_delta
  -> Chat 追加 assistant message
  -> Tool Timeline 展示工具过程
  -> Diff Preview 展示文件建议和 findings
  -> 用户查看 preview
  -> 用户 apply / reject / cancel / retry
  -> 出错时用 requestId / runId 排查
```

## 4. 核心数据模型

### Run

`Run` 表示一次 AI review 任务，是系统中心实体。

最小字段：

- `id`
- `status`
- `createdAt`
- `updatedAt`

状态：

- `idle`
- `running`
- `tooling`
- `failed`
- `cancelled`
- `done`

设计原因：

> Message、ToolCall、FileChange 都围绕 Run 归属。前端消费 SSE 事件时也要先校验 run id，避免旧响应污染当前 UI。

### Message

`Message` 表示用户、assistant、system、tool 消息。

最小字段：

- `id`
- `runId`
- `role`
- `content`
- `status`

状态：

- `streaming`
- `done`
- `error`

### ToolCall

`ToolCall` 表示 AI 工具执行过程。

最小字段：

- `id`
- `runId`
- `name`
- `status`
- `summary`
- `details`
- `input`
- `output`
- `startedAt`
- `endedAt`

状态：

- `pending`
- `running`
- `success`
- `failed`
- `skipped`

### FileChange

`FileChange` 表示 AI 生成的文件变更建议。

最小字段：

- `id`
- `path`
- `type`
- `oldContent`
- `newContent`
- `status`

状态：

- `suggested`
- `applied`
- `rejected`

### PreviewState / ActivePreview

Preview 是产物预览状态，独立于 run。

原因：

> run done 只表示 AI 任务完成，不代表 preview 已经 ready。用户 apply 文件后，run 不一定重跑，但 preview 可能需要 refresh。

当前 Demo 使用：

- `status`
- `fileId`
- `previewId`
- `version`

### ReviewFinding

结构化 review 结果。

最小字段：

- `id`
- `filePath`
- `severity`
- `category`
- `title`
- `explanation`
- `suggestion`

## 5. 状态归属

### App 顶层状态

当前 Demo 顶层维护：

- `activeRun`
- `chatMessages`
- `activeToolCalls`
- `activeFileChanges`
- toast 状态

原因：

> Chat、Timeline、Diff Preview 都依赖同一个 run 生命周期。把 run 相关状态提升到 App，有利于 cancel、retry、failed、stale response 统一收口。

### 派生状态

`canCancel / canRetry / canReviewResult / isActive` 这类状态不单独存储，而是从 `run.status` 派生。

原因：

> 避免多个 boolean 表达互斥状态导致不一致。

### Preview 独立状态

Preview 不属于 run.status。

原因：

- run done 后 preview 可能仍在 starting。
- apply 文件后 preview 可能进入 refreshing。
- preview error 不一定意味着 run failed。

## 6. 状态机

run 主状态：

```text
idle -> running -> tooling -> done
running/tooling -> failed
running/tooling -> cancelled
failed/cancelled -> retry(new run)
```

关键规则：

- `done / failed / cancelled` 是终态。
- retry 创建新 run id。
- cancel 后旧 chunk 不能再写 UI。
- failed 后可以 retry。
- stale event 必须按 run id 丢弃。

## 7. SSE 协议与事件

当前最小接口：

```text
POST /api/chat
POST /api/runs/:id/cancel
GET /api/health
```

SSE events：

```text
event: run_created
data: {"requestId":"req-1","runId":"run-1","status":"running"}

event: tool_status
data: {"requestId":"req-1","runId":"run-1","toolCallId":"tool-1","name":"parse_diff","status":"running"}

event: message_delta
data: {"requestId":"req-1","runId":"run-1","content":"..."}

event: done
data: {"requestId":"req-1","runId":"run-1","status":"done"}

event: error
data: {"requestId":"req-1","runId":"run-1","error":{"code":"STREAM_TIMEOUT","message":"..."}}
```

前端处理原则：

- 网络 chunk 不等于完整业务事件。
- 先按 SSE frame 边界缓存和切分。
- 完整 frame 后再 parse JSON。
- parse 后按 event type 更新状态。
- 所有事件先校验 run id。

## 8. 安全边界

### LLM 输出安全

原则：

> LLM 输出本质上是外部输入，不能直接当可信 HTML 渲染。

当前 Demo：

- malicious markdown mock。
- `sanitizeMarkdown`。
- safety panel 展示 raw / sanitized / blocked items。

生产演进：

- 使用成熟 sanitize 库。
- 更完整 Markdown AST 解析。
- CSP。
- 后端内容安全校验。

### 敏感操作确认

前端负责：

- 展示将要修改的文件。
- 展示操作类型。
- 展示风险等级。
- 展示回滚提示。
- 要求用户确认。

后端负责：

- 校验项目权限。
- 校验文件写入权限。
- 校验 tool 是否允许执行。

结论：

> 前端 confirm 是透明度和防误触，不等于权限控制。

### iframe / postMessage 安全

preview 通信必须校验：

- `origin`
- `source`
- `type`
- `payload`
- `previewId`

否则旧 iframe 或恶意消息可能覆盖当前 preview 状态。

## 9. 性能风险与优化

高风险场景：

- 长消息。
- 高频 streaming chunk。
- 长日志。
- 长 diff。
- Timeline item 过多。
- 自动滚动频繁触发布局。

当前 Demo 已做：

- 抽出 `MessageList` / `MessageItem`。
- 使用 memo 降低无关重渲染风险。
- Diff 只展示 selected file。
- Timeline 支持展开/折叠。

后续可做：

- chunk batching。
- requestAnimationFrame 合并 UI 更新。
- 虚拟列表。
- 长 diff 默认折叠。
- React Profiler 录制真实场景。

## 10. 测试策略

当前测试重点：

- run 状态机合法 / 非法转移。
- stream abort 后不触发 pending chunks。
- SSE parser 半包 frame。
- structured stream parser。
- postMessage validator。
- LLM sanitize。

原则：

> AI 前端测试优先测状态边界和协议边界，不测模型具体输出。

还可以补：

- Chat submit 到 message done 的组件测试。
- cancel endpoint 的集成测试。
- preview refresh 的组件测试。
- 长消息性能基准。

## 11. 部署与排查

当前 Demo 支持：

- `npm run dev`
- `npm run dev:server`
- `npm run test`
- `npm run build`
- `npm run lint`
- `npm run preview`

后端提供：

- `/api/health`
- `/api/chat`
- `/api/runs/:id/cancel`

排查路径：

### 页面打不开

```text
服务是否启动
-> 端口是否正确
-> 静态资源是否 200
-> Console 是否报错
-> build / preview 是否通过
```

### AI 一直转圈

```text
run/message 状态
-> /api/chat 是否建立
-> SSE event 是否到达
-> done/error 是否缺失
-> requestId/runId 查后端日志
-> tool/model 是否超时
-> stale event 是否被丢弃
```

### SSE 不实时

```text
Content-Type 是否 text/event-stream
-> event/data 是否持续到达
-> 是否 CORS / cancelled
-> 后端是否 disconnect
-> 代理是否 buffering
```

## 12. Trade-off

### SSE vs WebSocket

当前选择 SSE。

原因：

- 当前主要是服务端向前端单向推送。
- SSE 简单。
- 符合 HTTP。
- 易于 Demo 闭环。

WebSocket 适合：

- 高频双向通信。
- 多人协作。
- 实时控制复杂协议。

### 内存 Map vs 数据库

当前选择内存 Map。

原因：

- 第 9 周目标是最小后端闭环。
- 先证明 run、event、cancel、日志字段。

生产演进：

- 数据库存 run / message / tool / file change。
- Redis 做 event buffer / rate limit / cancel flag。
- worker 处理真实 tool/model。

### mock preview vs real runtime preview

当前选择 mock preview。

原因：

- 第 7 周目标是状态同步和安全边界。
- 先证明 previewId/version 和 postMessage 校验。

生产演进：

- 独立 sandbox。
- 真实构建或预览服务。
- 权限隔离。
- 资源限制。

### README checklist vs 监控平台

当前选择 README checklist。

原因：

- 第 10 周目标是能说明怎么跑、怎么验、怎么查。
- 不做完整监控平台。

生产演进：

- error tracking。
- metrics dashboard。
- distributed tracing。
- alerting。

## 13. 后续演进

优先级从高到低：

1. 真实后端持久化 run / message / tool / file change。
2. 服务端主动推 `cancelled` event。
3. event buffer 和 SSE 断线恢复。
4. 真实 tool execution mock boundary。
5. 真实 preview sandbox。
6. 权限和 project ownership。
7. 长消息虚拟列表。
8. 长 diff 性能优化。
9. 线上日志 / metrics / trace。
10. 更完整 E2E。

## 14. 5 分钟系统设计口述版

这是一个面向开发者的 AI Code Review 工作台。目标是让用户提交 review 请求后，能看到 AI 的流式分析、工具执行过程、结构化 findings、文件 diff 和 preview，并对文件修改进行 apply/reject/cancel/retry。非目标是完整 IDE、真实模型训练、完整后端平台和完整权限系统。

核心流程是：用户提交 review，系统创建 run，后端通过 SSE 推送 run_created、tool_status、message_delta、done/error。前端用 Chat 展示流式消息，用 Tool Timeline 展示工具过程，用 Diff Preview 展示文件变更和结构化 findings。用户可以确认 apply、reject、cancel 或 retry，出问题时可以用 requestId/runId 排查。

数据模型上，我会以 Run 为中心。Message、ToolCall、FileChange 都挂在 Run 下，PreviewState 独立维护，因为 run done 不代表 preview ready。状态上用显式 run status 和 message status，派生 canCancel/canRetry，避免多个 boolean 表达互斥状态。

协议上当前用 SSE，因为主要是服务端向前端单向推送生成结果，比 WebSocket 更简单。前端不能直接 parse network chunk，而是用 SSE parser 缓存完整 frame 后再 parse，并且所有事件都先校验 run id，避免 stale response。

安全上，LLM 输出按外部输入处理，需要 sanitize；敏感操作要用户 confirm，但真正权限由后端校验；preview iframe 和 postMessage 要校验 origin、source、type、payload、previewId。性能上，长消息、长日志、长 diff 是风险点，当前先用 MessageList memo、diff selected file、Timeline 折叠，后续可做虚拟列表和 chunk batching。

测试上，我优先测状态机、parser、validator、sanitize 和 stream abort。排查上，README 提供本地启动、health check、SSE curl、页面打不开、AI 转圈、SSE 断线 checklist。当前 Demo 使用最小 Node backend 和内存 Map 证明闭环，生产会继续补数据库、权限、event buffer、Redis、监控和真实部署。

## 15. 面试时不要这么讲

- 不要只说“我用了 React 组件拆分”。
- 不要把 Demo mock 说成生产系统。
- 不要忽略 run id / request id。
- 不要只讲 Chat，不讲 Tool Timeline / Diff / Preview。
- 不要只讲 happy path，不讲 cancel / retry / failed。
- 不要说前端 confirm 就等于权限控制。
- 不要说加 memo 就解决了性能。
- 不要说有 README 就等于有监控。
