# Production Debugging / AI App Troubleshooting

## 可能问法

- 页面打不开你怎么查？
- AI 一直转圈你怎么查？
- SSE 断线或不实时你怎么查？
- Nginx buffering 为什么会影响 SSE？
- logs、metrics、trace 分别解决什么问题？
- request id 和 run id 在排查里怎么用？
- 线上前端报错怎么定位到源码？

## 60 秒回答骨架

AI 应用排查我会先分层，不会只看 UI loading。排查链路是：浏览器页面、静态资源、前端 JS、API 请求、SSE 连接、后端 run、tool/model 调用、日志和指标。

如果 AI 一直转圈，我会先看前端 run 是否还在 `running / tooling`，assistant message 是否还在 `streaming`；再看 Network 里的 `/api/chat` 是否建立，SSE 是否收到 `run_created / message_delta / done / error`；然后用 request id 和 run id 查后端日志，看 run 是卡在 tool、model、timeout、disconnect，还是前端因为 stale event 防护丢弃了事件。

如果是 SSE 断线或不实时，我会看浏览器侧状态码、`Content-Type: text/event-stream`、CORS、请求是否 Cancelled、event/data 是否持续到达；后端侧看 SSE header、write/flush、client disconnect、run 状态；如果经过 Nginx 或网关，还要看 response buffering 是否导致后端写了 event 但浏览器收不到。

日志、指标、链路追踪各自解决不同问题：logs 查单次问题，metrics 看整体健康度，比如错误率、超时率、P95/P99；trace 看一次请求从前端到后端、模型、工具调用的完整路径。

## 60 秒口述版

如果线上 AI 一直转圈，我会先把问题分层，而不是只看 loading。第一层看前端状态：当前 run 是 `running`、`tooling` 还是已经 `done/failed`，assistant message 是否还停在 `streaming`。第二层看浏览器 Network，确认 `/api/chat` SSE 是否建立，状态码是不是 200，响应头是不是 `text/event-stream`，有没有收到 `run_created / message_delta / done / error`。

如果前端连接正常但没有收口，我会用 event 里的 request id 和 run id 去查后端日志，确认 run 有没有创建、有没有进入 tooling、tool 或 model 是否超时、是否发生 client disconnect。还要看前端是否因为 run id 不一致把旧事件丢掉。

如果是 SSE 不实时，我会进一步看代理层，比如 Nginx buffering。SSE 是长连接，后端一段段写 event，浏览器希望实时收到；如果代理先缓存响应，就会导致 UI 看起来一直转圈，最后事件一次性到达。

最后我会用 logs、metrics、trace 分工定位：logs 查单次 run，metrics 看错误率、超时率、P95/P99，trace 串起前端、后端、模型和工具的完整链路。

## 口述验收通过版

我会先分层排查，不会只看 loading。第一步看前端状态：当前 run 是 `running`、`tooling`，还是已经 `done/failed`；assistant message 是否还停在 `streaming`。第二步看 Network，确认 `/api/chat` SSE 是否建立，状态码是否正常，响应头是不是 `text/event-stream`，有没有收到 `run_created / message_delta / done / error`。

如果前端连接正常但没有收口，我会用 request id 和 run id 查后端日志，看 run 是否创建、tool 是否卡住、模型是否超时、是否发生 client disconnect。再看代理和环境问题，比如 CORS、HTTPS、Nginx buffering，因为代理 buffering 会导致后端写了事件但浏览器收不到。

最后我会根据状态收口：超时进入 failed 并允许 retry，用户取消进入 cancelled，旧事件按 run id 丢弃。同时用 logs 查单次 run，用 metrics 看错误率、超时率和 P95/P99，用 trace 串起前端、后端、模型和工具链路。

## 三类故障模板

### 页面打不开

排查顺序：

1. URL 和端口是否正确。
2. 前端 dev / preview 服务是否启动。
3. 是否监听 `0.0.0.0`，远程环境能否访问。
4. `index.html`、JS、CSS 是否返回 200。
5. Console 是否有 JS runtime error。
6. API base url / env 是否配置错。
7. `npm run build` 是否通过。
8. `npm run preview` 是否能打开生产产物。

一句话：

> 页面打不开我会先确认服务和资源是否可达，再看前端运行时错误和构建产物，不会直接猜业务代码问题。

### AI 一直转圈

排查顺序：

1. 前端 run 是否在 `running / tooling`。
2. assistant message 是否还在 `streaming`。
3. `/api/chat` SSE 是否建立。
4. 是否收到 `run_created`。
5. 是否收到 `message_delta`。
6. 是否收到 `done / error / cancelled`。
7. 后端 run 状态是否推进。
8. 后端日志里是否有相同 `requestId / runId`。
9. tool call / model call 是否超时。
10. 是否被前端 stale event 防护丢弃。

一句话：

> AI 一直转圈通常是 run 没有收口，我会从前端状态、SSE 事件、后端 run、tool/model 超时和 stale event 防护逐层定位。

### SSE 断线或不实时

浏览器侧：

- `/api/chat` 是否 200。
- `Content-Type` 是否是 `text/event-stream`。
- 是否有 CORS 错误。
- 请求是否被 Cancelled。
- event/data 是否持续到达。

后端侧：

- 是否设置 SSE header。
- 是否持续写入事件。
- 是否 flush。
- 是否记录 client disconnect。
- run 是否进入 `done / failed / cancelled`。

代理层：

- 是否开启 response buffering。
- 是否压缩或缓存 SSE 响应。
- 连接超时是否太短。

一句话：

> SSE 不实时要重点查代理 buffering，因为后端可能已经写了 event，但代理没有立刻转发给浏览器。

## 当前 Demo 证据

- `README.md`
  - 本地启动命令。
  - 端口说明。
  - `/api/chat` curl 验证。
  - `/api/runs/:id/cancel` 验证。
  - 页面打不开 / AI 转圈 / SSE 断线 checklist。
- `server/sse-server.mjs`
  - 最小 SSE backend。
  - 结构化 JSON 日志。
  - `requestId / runId / eventType / runStatus / errorCode / durationMs`。
- `src/App.tsx`
  - 前端按 run id 消费 SSE 事件。
  - Cancel / Stop generating 接入 cancel endpoint 和本地收口。
- `src/streamAdapter.ts`
  - SSE frame parser。
  - 避免直接 parse 不完整 chunk。
- `src/streamAdapter.test.ts`
  - 覆盖半包 frame 和多 frame chunk。
- `A-todos/knowledge-points/10-deployment-monitoring-debugging.md`
  - 第 10 周纯知识文档。

## 关键概念

### request id

一次请求或链路追踪标识。

用于：

- 串前端请求。
- 串后端日志。
- 串模型和工具调用。

### run id

一次 AI 任务标识。

用于：

- run 状态查询。
- message/tool/file change 归属。
- cancel / retry。
- stale event 防护。

### logs

查单次问题。

例子：

- 某个 run 为什么 failed。
- 某个 tool 为什么超时。

### metrics

看整体健康度。

例子：

- 错误率。
- 超时率。
- cancel rate。
- time to first token。
- P95 / P99。

### trace

看一次请求经过哪些阶段。

例子：

```text
request -> create run -> model call -> tool call -> stream event -> done
```

## 追问与应对

追问：为什么 dev 正常不代表线上正常？

回答：dev 有 HMR 和开发服务器，生产走 build 产物、静态资源路径、环境变量和代理配置。dev 正常只能说明开发环境可用，上线前还要跑 build 和 preview，确认 dist 产物、资源路径和 API 地址没问题。

追问：SSE 为什么不用普通接口轮询？

回答：轮询可以做，但 AI 输出是连续生成的，SSE 更适合服务端持续推送文本和 tool 状态。它比轮询实时，也比 WebSocket 更简单，适合单向服务端推送。

追问：SSE 断了怎么恢复？

回答：最小 Demo 里先本地收口并允许 retry。生产里可以用 run id 查询当前 run 状态，用 event buffer 短时间缓存事件，前端重连后补齐缺失事件。Redis 可以用于 event buffer 或 cancel flag，但第 10 周不实现。

追问：Nginx buffering 为什么影响 SSE？

回答：SSE 依赖服务端事件实时到达浏览器。如果代理把响应缓存起来，浏览器就收不到逐步 event，UI 会像卡住，最后可能一次性收到很多事件。所以 SSE 路径通常要关闭 buffering，并验证事件是否实时到达。

追问：线上报错怎么定位源码？

回答：先看错误日志和用户上下文，再用 sourcemap 把压缩后的堆栈映射回源码。sourcemap 能提高定位效率，但可能暴露源码，所以生产环境要控制访问权限或只上传到错误监控平台。

追问：如果 run 已经 done，但前端还在 loading 呢？

回答：这说明后端和前端状态不一致。我会查 SSE 里是否发出 done、浏览器是否收到 done、前端是否因为 run id 不一致丢弃事件，或者 message 状态没有从 `streaming` 更新到 `done`。

## 不该怎么答

- 不要只说“看 Console”。
- 不要把所有问题都归因到后端。
- 不要只看接口状态码，不看 SSE event。
- 不要忽略 request id / run id。
- 不要把 logs、metrics、trace 混成一个概念。
- 不要说“加 Redis 就好了”，但讲不清 Redis 解决哪一类问题。
- 不要把 README checklist 说成完整生产监控体系。

## 自测题

1. 页面打不开时，你第一步查什么？
2. `ERR_CONNECTION_REFUSED` 和 `ERR_EMPTY_RESPONSE` 大概分别说明什么？
3. AI 一直转圈时，前端状态层要看哪两个状态？
4. SSE 是否正常，浏览器 Network 里至少看哪几个点？
5. 后端 run 停在 `tooling` 可能说明什么？
6. run 已经 done，但前端还在 loading，可能是什么原因？
7. Nginx buffering 为什么会让 SSE 看起来卡住？
8. request id 和 run id 在排查里分别怎么用？
9. logs、metrics、trace 分别回答什么问题？
10. P95 / P99 为什么比平均值更适合看 AI 长尾体验？

## 本卡新增作品集证据

- `A-todos/knowledge-points/10-deployment-monitoring-debugging.md`
- `A-todos/ai-code-review-workbench/README.md`
- `A-todos/ai-code-review-workbench/server/sse-server.mjs`
- `A-todos/ai-code-review-workbench/src/App.tsx`
- `A-todos/ai-code-review-workbench/src/streamAdapter.ts`
- `A-todos/learning-progress.md`
