# 第 3 周知识点：流式协议与中断

## 1. 流式 Chat 的本质

### 核心概念

流式 Chat 不是“打字机动画”，而是服务端或数据源分多次返回内容，前端边接收、边解析、边渲染。

一个完整流式消息通常有生命周期：

```text
created -> streaming -> done
created -> streaming -> error
created -> streaming -> cancelled
```

### 关键状态

- message id：标识同一条 assistant message。
- run/request id：标识这条消息属于哪次任务。
- content：已收到的内容。
- status：streaming、done、error。

### 面试说法

流式输出不应该每个 chunk 都新增一条消息，而是先创建一条 assistant message，状态是 streaming，后续 chunks append 到同一条消息。结束后改成 done，失败时改成 error，用户主动停止时要收口状态并阻止后续 chunk 写入。

## 2. Chunk append 模型

### 核心概念

chunk 是流式数据的一小段，不一定是完整句子，也不一定是完整 JSON。

处理步骤：

1. 创建目标 message。
2. 接收 chunk。
3. 校验 chunk 是否属于当前任务。
4. append 到目标 message。
5. done / error / cancel 时收口。

### 常见风险

- chunk 顺序错乱。
- chunk 晚到。
- chunk 属于旧任务。
- partial JSON 被当成完整 JSON 解析。
- 每个 chunk 触发过重渲染。

### 判断标准

- 普通文本：可以直接 append。
- Markdown：需要考虑未闭合代码块。
- JSON：需要结构化 parser，不能每个 chunk 直接 `JSON.parse`。
- 长文本：需要考虑渲染性能和批量更新。

## 3. SSE

### 核心概念

SSE，全称 Server-Sent Events，是浏览器接收服务端单向事件流的一种机制。

特点：

- 服务端到浏览器单向推送。
- 基于 HTTP。
- 原生 `EventSource` 支持自动重连。
- 适合文本事件流。
- 不适合浏览器向服务端高频双向通信。

### 适合场景

- AI Chat 文本流。
- Agent 执行进度。
- 任务状态更新。
- 日志式事件推送。

### 不适合场景

- 实时协同编辑。
- 游戏或高频双向消息。
- 客户端需要频繁发送控制帧。

### 面试说法

如果需求主要是服务端持续把模型输出、工具进度推给浏览器，SSE 通常比 WebSocket 简单。它是单向事件流，适合 AI Chat 和 Agent timeline。只有当业务需要双向高频通信时，我才会优先考虑 WebSocket。

## 4. WebSocket

### 核心概念

WebSocket 是浏览器和服务端之间的双向长连接通信协议。

特点：

- 双向通信。
- 适合低延迟、高频交互。
- 协议和连接管理更复杂。
- 需要更多心跳、重连、鉴权和服务端资源管理。

### 适合场景

- 实时协同。
- 聊天室双向消息。
- 游戏。
- 多端同步。
- 高频控制指令。

### 面试说法

WebSocket 的优势是双向和实时，但复杂度更高。如果 AI Chat 只是服务端往前端推生成内容，用 WebSocket 可能是过度设计。除非产品需要客户端频繁发送控制事件或多端实时协同，否则 SSE 更轻。

## 5. Fetch Stream

### 核心概念

fetch stream 指通过 `fetch` 读取响应体的 `ReadableStream`。

常见 API：

- `response.body`
- `getReader()`
- `TextDecoder`
- `AbortController`

基本流程：

```ts
const response = await fetch(url, { signal })
const reader = response.body?.getReader()
const decoder = new TextDecoder()

while (true) {
  const { done, value } = await reader.read()
  if (done) break
  const text = decoder.decode(value, { stream: true })
}
```

### 适合场景

- 后端用普通 HTTP response body 分块返回。
- 需要自定义流解析。
- 不想使用 `EventSource`。
- 需要更灵活地设置请求头、POST body 或鉴权。

### 注意点

- fetch stream 不是 SSE 本身。
- 它只是读取流式响应体。
- 如果响应体里传的是 SSE 格式，还需要按 SSE event 格式解析。
- 浏览器和网关缓冲会影响实时性。

## 6. SSE vs WebSocket vs Fetch Stream

| 方案 | 通信方向 | 优点 | 风险 | 适合 |
|---|---|---|---|---|
| SSE | 服务端到客户端 | 简单、适合文本事件、自动重连 | 单向、部分场景鉴权不便 | AI 输出、进度事件 |
| WebSocket | 双向 | 低延迟、双向、高频 | 连接管理复杂、服务端成本更高 | 协同、游戏、双向实时 |
| Fetch Stream | 请求响应流 | 灵活、可 POST、可自定义头 | 需要自己解析和管理中断 | 自定义流式接口 |

### 面试判断

- 单向服务端推送：优先 SSE。
- 双向高频通信：WebSocket。
- 需要 POST + 自定义 header + 读响应体流：fetch stream。
- 只是前端验证状态：先用 mock stream。

## 7. AbortController

### 核心概念

AbortController 用来取消支持 abort signal 的异步操作，最常见是 `fetch`。

基本用法：

```ts
const controller = new AbortController()

fetch('/api/stream', {
  signal: controller.signal,
})

controller.abort()
```

### 能解决什么

- 主动中断 fetch。
- 停止读取 stream。
- 释放不必要的网络和计算资源。
- 让 UI 的 stop/cancel 有底层中断能力。

### 不能解决什么

- 不能保证所有旧 callback 都不会执行。
- 不能自动更新业务状态。
- 不能替代 request id / run id 校验。
- 不能区分用户取消和网络失败的业务语义。

### 面试说法

AbortController 解决的是请求或流读取的中断，但业务上的停止生成还需要更新 UI 状态，并阻止旧 chunk 继续写入。因此我会同时做 abort 和身份校验：abort 尽量中断底层请求，runId 校验保证晚到事件不会污染当前状态。

## 8. Stop generating

### 核心概念

Stop generating 是用户主动终止一次生成。

它至少要处理三层：

- UI 层：按钮、loading、streaming message 收口。
- 业务层：任务状态进入 cancelled。
- 技术层：abort 请求或停止 stream reader。

### 常见误区

- 只隐藏按钮，不停止数据写入。
- 把用户取消当作系统失败。
- 不保留已生成内容。
- 取消后 message 仍显示 streaming。
- 新任务开始后旧 chunk 继续 append。

## 9. Stream error

### 核心概念

stream error 是系统、网络、协议或服务端错误导致流中断。

它和用户主动 stop 不同：

- stop：用户主动取消。
- error：系统未能完成。

### 应处理状态

- 当前任务进入 failed。
- 当前 streaming message 进入 error。
- 相关过程状态进入 failed 或停止。
- UI 提供 retry 或错误说明。

### 常见误区

- error 后只改 message，不改任务状态。
- error 和 cancel 混成同一种文案。
- error 后旧 chunks 仍然能写入。

## 10. Nginx buffering 风险

### 核心概念

流式接口需要中间层尽量不要缓冲响应，否则服务端虽然分块发送，浏览器却可能等缓冲满或请求结束后才看到内容。

常见影响因素：

- 反向代理缓冲。
- CDN 缓冲。
- 压缩策略。
- 响应头配置。
- 服务端 flush 行为。

### 面试说法

如果本地流式正常、线上变成一次性返回，我会排查服务端是否 flush、响应头是否适合流式传输，以及 Nginx / CDN 是否开启 buffering。这个问题不属于前端代码本身，但前端需要知道它会影响流式体验。

## 11. 自测题

- 为什么流式 Chat 不应该每个 chunk 新增一条 message？
- SSE 和 WebSocket 的核心差异是什么？
- fetch stream 和 SSE 是一回事吗？
- Stop generating 和 stream error 有什么区别？
- AbortController 取消请求后，为什么仍然需要 runId 校验？
- partial JSON 为什么不能每个 chunk 直接 parse？
