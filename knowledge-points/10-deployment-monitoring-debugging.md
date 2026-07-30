# 第 10 周知识点：部署、监控与排查

## 1. 本周目标

第 10 周解决的问题是：AI 应用 Demo 跑起来以后，页面打不开、AI 一直转圈、SSE 断线时，前端如何定位问题，并能在面试中讲清排查路径。

本周不做：

- 不做完整 DevOps 平台。
- 不做完整监控系统。
- 不做复杂 CI/CD。
- 不做 Kubernetes。
- 不做真实 Nginx 生产部署。
- 不做完整日志平台。
- 不实现 Redis。

本周要掌握：

- 一键本地跑。
- build / preview / dev server 区别。
- 页面打不开排查。
- AI 一直转圈排查。
- SSE 断线排查。
- Nginx buffering 与 SSE 的关系。
- sourcemap / env / CORS 基础排查。
- request id / run id 串日志。
- P95 / P99、错误率、超时率口述。
- 后端 run 状态机排查。
- timeout / cancel / idempotency。
- Redis 使用场景口述。

边界提醒：

> 第 10 周目标是能回答“AI 一直转圈怎么查，SSE 断了怎么查”。保一键跑、部署说明和排查手册，不扩成完整监控平台。

## 2. 排查的核心思路

排查不是猜。

一个 AI 应用问题通常要从这条链路里定位：

```text
Browser UI
  -> static assets / frontend bundle
  -> API request
  -> SSE connection
  -> backend run
  -> tool call / model call
  -> logs / metrics / trace
```

面试里不要只说“看控制台”。

更好的说法是：

> 我会先判断问题发生在哪一层：页面资源是否加载、前端 JS 是否报错、接口是否请求成功、SSE 是否建立、后端 run 是否推进、tool/model 是否超时。排查时用 request id 和 run id 串起浏览器 Network、前端日志、后端日志和 run 状态。

## 3. 一键本地跑要包含什么

一个可交付 Demo 至少要让别人知道：

- 依赖怎么装。
- 前端怎么启动。
- 后端怎么启动。
- 端口分别是什么。
- 环境变量有哪些。
- 健康检查怎么确认。
- 常见失败怎么排查。

最小说明可以是：

```bash
npm install
npm run dev -- --host 0.0.0.0 --port 5173
npm run dev:server
```

当前 Demo 的最小访问路径：

```text
Frontend: http://<host>:5173
Backend:  http://<host>:5174
SSE:      POST /api/chat
Cancel:   POST /api/runs/:id/cancel
```

## 4. dev / build / preview 的区别

### dev

开发模式。

特点：

- 有 HMR。
- 构建快。
- 适合本地调试。
- 不代表生产构建一定没问题。

### build

生产构建。

特点：

- TypeScript / bundler 做完整构建。
- 产物进入 `dist`。
- 能暴露类型错误、打包错误、资源路径错误。

### preview

本地预览生产产物。

特点：

- 用生产构建结果启动静态服务。
- 更接近部署后的资源访问。
- 适合验证 build 后页面是否能打开。

面试说法：

> 本地 dev 正常不代表生产可用。上线前至少要跑 build，并用 preview 或静态服务验证 dist 产物，避免资源路径、环境变量和构建优化导致的问题。

## 5. 页面打不开怎么查

页面打不开先分层。

### 1. 地址和端口

检查：

- URL 是否正确。
- 端口是否启动。
- host 是否监听 `0.0.0.0`。
- 防火墙或代理是否拦截。

常见现象：

- `ERR_CONNECTION_REFUSED`：服务没启动或端口不通。
- `ERR_EMPTY_RESPONSE`：服务接受连接但没有正确响应，或进程异常退出。
- `404`：资源路径或路由配置问题。

### 2. 静态资源

检查：

- `index.html` 是否返回。
- JS / CSS 是否 200。
- chunk 文件是否 404。
- base path 是否配置错。

### 3. 前端运行错误

检查：

- Console 是否有 JS error。
- 是否因为环境变量缺失导致初始化失败。
- 是否因为 API 地址错误导致页面卡住。

### 4. 构建产物

检查：

- `npm run build` 是否通过。
- `npm run preview` 是否能打开。
- 是否存在大小写路径问题。
- 是否有 sourcemap 辅助定位。

## 6. AI 一直转圈怎么查

AI 一直转圈，本质上是 run 没有收口。

排查顺序：

1. 前端状态是否还在 `running / tooling`。
2. assistant message 是否停在 `streaming`。
3. Network 里 `/api/chat` 是否建立。
4. SSE 是否收到 `run_created`。
5. 是否收到 `message_delta`。
6. 是否收到 `done / error / cancelled`。
7. 后端 run 状态是否推进。
8. 后端日志里是否有相同 `requestId / runId`。
9. tool call / model call 是否超时。
10. 是否被前端 stale event 防护丢弃。

面试说法：

> AI 一直转圈我不会只看 UI loading。我会先看 run id 对应的前端状态，再看 Network 里的 SSE 是否建立，事件有没有 `run_created / message_delta / done / error`，然后用 request id / run id 查后端日志，确认 run 是卡在 tool、model、timeout 还是事件没有被前端消费。

## 7. SSE 断线怎么查

SSE 断线要区分：

- 连接没建立。
- 建立后马上断。
- 有事件但迟迟不结束。
- 代理层缓冲导致前端收不到实时事件。
- 前端 abort。
- 后端超时。

### 浏览器侧

检查：

- `/api/chat` 请求是否 200。
- Response header 是否是 `text/event-stream`。
- 是否有 CORS 错误。
- 请求是否被 Cancelled。
- Response 是否持续出现 event/data。

### 后端侧

检查：

- 是否设置 SSE 响应头。
- 是否定期写入事件。
- 是否 flush。
- 是否监听 client disconnect。
- run 是否进入 failed / cancelled / done。

### 代理层

如果经过 Nginx 或网关，要关注 buffering。

SSE 需要事件尽快到浏览器。如果代理把响应缓冲起来，后端虽然写了事件，前端却可能长时间看不到。

面试说法：

> SSE 断线或不实时，我会同时看浏览器 Network、后端日志和代理配置。重点确认 `Content-Type: text/event-stream`、连接是否持续、事件是否实际到达浏览器，以及代理是否开启了响应 buffering。

## 8. Nginx buffering 为什么会影响 SSE

普通 HTTP 响应可以等内容完整后再返回。

SSE 不一样：

- 它是长连接。
- 服务端会一段一段写事件。
- 前端希望尽快收到每个 event。

如果代理层开启 buffering，可能出现：

- 后端已经写了 event。
- 代理先缓存，不立即转发。
- 浏览器看起来像“一直转圈”。
- 最后一次性收到很多事件，失去流式体验。

常见处理思路：

- 后端设置 `Content-Type: text/event-stream`。
- 后端设置 `Cache-Control: no-cache`。
- 后端避免压缩和缓冲 SSE 响应。
- 代理对 SSE 路径关闭 buffering。
- 通过 curl 或浏览器 Network 验证事件是否实时到达。

## 9. sourcemap 查什么

sourcemap 用于把生产环境压缩后的 JS 错误映射回源码。

它能帮助定位：

- 哪个组件报错。
- 哪个文件哪一行触发异常。
- 异步回调里哪里出错。
- 打包后代码难读的问题。

注意：

- sourcemap 可能暴露源码。
- 生产环境是否开放 sourcemap 要结合安全策略。
- 面试里不需要展开平台实现，只要能说清作用和风险。

## 10. 环境变量怎么查

AI 前端常见环境变量：

- API base url。
- SSE endpoint。
- preview host。
- auth domain。
- feature flag。

常见问题：

- 本地是 `localhost`，部署后仍请求 `localhost`。
- dev 和 build 使用了不同 env。
- 前端写死 API host。
- HTTPS 页面请求 HTTP API 导致 mixed content。
- CORS origin 不匹配。

排查方式：

- 看 Network 请求地址。
- 看构建时 env。
- 看部署环境变量。
- 看浏览器 Console 的 CORS / mixed content 报错。

## 11. 日志字段怎么设计

AI 应用日志要能串链路。

最小字段：

- `timestamp`
- `requestId`
- `runId`
- `userId`
- `projectId`
- `messageId`
- `toolCallId`
- `eventType`
- `runStatus`
- `errorCode`
- `durationMs`

面试说法：

> 我不会只打一段自然语言日志。AI 应用排查要靠结构化字段，把前端请求、后端 run、SSE event、tool call、错误码和耗时串起来。

## 12. trace / metrics / logs 的区别

### logs

回答“发生了什么”。

例子：

- run created。
- tool failed。
- stream timeout。

### metrics

回答“整体表现怎么样”。

例子：

- 请求量。
- 错误率。
- 超时率。
- P95 / P99 延迟。

### trace

回答“一次请求经过了哪些阶段”。

例子：

```text
request -> create run -> call model -> call tool -> stream event -> done
```

面试说法：

> logs 用来查单次问题，metrics 用来看整体健康度，trace 用来看一次请求跨前端、后端、模型和工具的链路。

## 13. P95 / P99 怎么理解

P95 表示 95% 的请求耗时不超过这个值。

P99 表示 99% 的请求耗时不超过这个值。

为什么不用平均值：

- 平均值会掩盖长尾问题。
- AI 应用很容易有少量请求特别慢。
- 用户体验常常被长尾请求影响。

AI 应用可关注：

- time to first token。
- time to done。
- tool call duration。
- stream error rate。
- cancel rate。
- timeout rate。

## 14. 后端 run 状态机排查

后端 run 状态可以帮助定位问题卡在哪。

最小状态：

```text
created -> running -> tooling -> done
running/tooling -> failed
running/tooling -> cancelled
failed/cancelled -> retry(new run)
```

排查时看：

- 是否创建 run。
- 是否进入 running。
- 是否进入 tooling。
- 是否卡在某个 tool。
- 是否进入 done。
- 是否因为 timeout 进入 failed。
- 是否被用户 cancel。

面试说法：

> 如果 AI 一直转圈，我会看 run 状态停在哪里。停在 running 可能是模型没返回，停在 tooling 可能是工具调用卡住，停在 done 但前端还 loading 可能是前端没有消费 done 或被 stale 防护丢弃。

## 15. timeout / cancel / idempotency

### timeout

系统认为任务超时。

处理：

- run 进入 `failed`。
- error code 用 `STREAM_TIMEOUT`。
- 前端展示可 retry。
- 日志记录 duration。

### cancel

用户主动取消。

处理：

- run 进入 `cancelled`。
- 停止继续推送。
- 可取消下游模型或工具调用。
- 前端本地收口。

### idempotency

同一个操作重复调用，不应该造成重复副作用。

场景：

- 用户重复点击 cancel。
- 网络重试导致同一请求发多次。
- retry 后旧请求回调又到达。

处理思路：

- cancel 已经 cancelled 时重复调用仍返回成功状态。
- apply file change 要有 change id 和状态校验。
- retry 创建新 run id。
- 前端按 run id 丢弃旧事件。

## 16. 权限边界怎么讲

前端能做：

- 展示当前用户将要操作什么。
- 提醒风险。
- 防误触确认。
- 不展示不该展示的入口。

后端必须做：

- 校验用户是否能访问 project。
- 校验用户是否能 cancel run。
- 校验用户是否能 apply file change。
- 校验 tool 是否允许执行。

面试说法：

> 前端确认和隐藏按钮只是体验层防误触，不等于权限控制。真正的 project 权限、run 权限和 tool 执行权限必须由后端校验。

## 17. Redis 使用场景口述

第 10 周不实现 Redis，但要能说场景。

### event buffer

SSE 断线后，短时间内缓存事件，前端重连后可以补拉。

### rate limit

限制用户请求频率，避免滥用模型或工具。

### distributed lock

多 worker 环境下，避免同一个 run 被多个 worker 同时处理。

### session cache

缓存用户 session 或项目权限信息，减少频繁查库。

### cancel flag

多实例下，用户 cancel 后让正在执行的 worker 能感知取消状态。

边界：

> Redis 是多实例可靠性和协作工具，不是第 10 周必须实现的功能。当前只做口述和排查边界。

## 18. 三类排查模板

### 页面打不开

```text
先看服务是否启动和端口是否正确；
再看 index.html、JS、CSS 是否返回；
再看 Console 是否有运行时错误；
再看 build/preview 是否正常；
最后看代理、CORS、HTTPS/mixed content。
```

### AI 一直转圈

```text
先看前端 run/message 状态；
再看 /api/chat SSE 是否建立；
再看事件是否有 run_created、message_delta、done/error；
再用 request id / run id 查后端日志；
最后定位是模型、tool、timeout、前端消费还是 stale 防护问题。
```

### SSE 断线

```text
先看 Network 状态码和 response header；
再看 text/event-stream 是否正确；
再看是否有 CORS、proxy buffering、timeout；
再看后端是否记录 client_disconnect；
最后看是否需要 event buffer 和重连恢复。
```

## 19. 面试回答模板

如果被问“AI 一直转圈怎么查”，可以这样答：

我会先把问题分层，不会只看 loading。第一步看前端状态：当前 run 是 `running`、`tooling` 还是已经 `done/failed`，assistant message 是否还在 `streaming`。第二步看 Network，确认 `/api/chat` SSE 是否建立，是否收到 `run_created / message_delta / done / error`。第三步用 request id 和 run id 查后端日志，看 run 是否创建、tool 是否卡住、模型是否超时、是否发生 client disconnect。第四步看代理和环境，比如 CORS、HTTPS、Nginx buffering。最后根据状态收口：超时进入 failed，可 retry；用户取消进入 cancelled；旧事件按 run id 丢弃。

## 20. 自测题

1. 页面打不开时，你第一步看什么？
2. dev 正常为什么不代表 build 正常？
3. AI 一直转圈可能卡在哪几层？
4. SSE 断线要看哪些 response header？
5. Nginx buffering 为什么会破坏流式体验？
6. sourcemap 能解决什么问题，有什么风险？
7. request id 和 run id 如何串日志？
8. logs、metrics、trace 有什么区别？
9. P95 / P99 为什么比平均值更适合看长尾体验？
10. timeout、cancel、disconnect 有什么区别？
11. idempotency 在 cancel / retry / apply 里怎么体现？
12. Redis 在 AI 应用排查和可靠性里有哪些场景？
