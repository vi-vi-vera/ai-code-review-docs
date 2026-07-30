# SSE / 流式 Chat / AbortController

## 可能问法

- AI Chat 的流式输出前端怎么设计？
- SSE、WebSocket、fetch stream 怎么选？
- 用户点击停止生成后，前端要处理哪些状态？
- 如何避免旧 stream chunk 污染新的 run？

## 60 秒回答骨架

AI Chat 流式输出我会先拆成两层：协议层负责把服务端返回拆成 chunks，UI 层负责把 chunks 追加到同一条 assistant message 上。前端状态上，不是每个 chunk 都新增一条消息，而是先创建一条 `status: 'streaming'` 的 assistant message，再逐步 append content，结束后改成 `done`。

当前 Demo 先用 `mockAssistantChunks` 模拟流式返回，没有直接接真实后端。流式数据源已经抽到 `streamAdapter.ts`，App 只处理 `onChunk / onDone / onError / abort` 这类通用事件。这样可以先验证前端核心状态：streaming message、Stop generating、stream error、runId 校验和 stale chunk 防护。

停止生成时，Demo 会把当前 run 转成 `cancelled`，把 streaming assistant message 收口为 `done`，并把当前 pending/running tool 标成 `skipped`。后续 chunks 到达前会检查 `isRunCurrent(runId)`，因为 run 已经不是 `running / tooling`，所以不会继续写入 UI。

流式失败时，Demo 会把当前 run 转成 `failed`，把 streaming assistant message 改成 `error`，并把 pending/running tool 标成 `failed`。这条路径用来验证错误态提示和后续 chunks 的停止写入。

## 60 秒口述版

AI Chat 的流式输出我会拆成两层：底层 stream adapter 负责接收 chunk，上层 UI 负责把 chunk 追加到同一条 assistant message。开始时先创建一条 `streaming` 状态的 assistant message，每个 chunk 到来时 append content，结束后改成 `done`，失败时改成 `error`。

用户点击 Stop generating 时，不只是隐藏按钮，而是要把当前 run 收口成 `cancelled`，把还没执行的 tool 标成 `skipped`，并通过 abort 停掉底层流。即使后续旧 chunk 晚到，也要校验 run id 和当前 run 状态，确认它仍属于 active run 才能写 UI。

真实协议可以是 SSE、fetch stream 或 WebSocket，但 UI 不应该直接绑定协议细节。我会用 adapter 暴露 `onChunk / onDone / onError / abort`，这样从 mock chunks 换到真实流时，主状态模型不用重写。

## 通用原则

- 一条 assistant 回复对应一条 message，chunks 追加到同一条 message。
- message 需要有 `streaming / done / error` 状态。
- 每个 chunk 都要带 request id / run id 语义。
- 停止生成不是只隐藏按钮，而是要阻止后续 chunk 继续写入。
- stream error 要和用户主动 stop 区分：前者是失败，后者是取消。
- UI 的 stop/cancel 和底层 AbortController 是两层：前者更新前端状态，后者中断网络请求。
- UI 层不直接绑定 mock timer / SSE / fetch stream，最好通过 adapter 暴露 `onChunk / onDone / onError / abort`。
- 真实 SSE 接入前，可以先用 mock chunks 验证前端状态模型。

## 判断标准

- 如果是服务端单向持续推送文本：优先考虑 SSE。
- 如果需要浏览器和服务端双向高频通信：再考虑 WebSocket。
- 如果只是在 `fetch` 响应体里读流：可以用 fetch stream。
- 如果当前还在做前端状态验证：先用 mock chunks，避免过早被后端和网关问题打断。
- 如果用户可以 stop：必须同时处理 UI 状态、网络中断、stale chunk 防护。
- 如果 stream 可能失败：必须把 run、message、tool 状态一起收口到失败态。
- 如果后续要替换真实协议：先把 mock stream 抽成 adapter，降低 UI 和数据源耦合。

## 3 分钟深挖

流式 Chat 的关键不是“怎么把字符串显示出来”，而是一次生成过程有生命周期。开始时要创建 assistant message，状态是 `streaming`；中间每个 chunk 到达时追加 content；结束时改成 `done`；失败时改成 `error`；用户停止时进入取消语义。

当前 Demo 里，`startMockAssistantStream(runId, assistantMessageId)` 用 chunks 模拟服务端分片。每个 chunk 写入前都会调用 `isRunCurrent(runId)`。这沿用了第 2 周状态机里的 stale response 防护：只有当前 run 仍处在 `running / tooling`，旧 callback 才允许写 UI。

`Stop generating` 做了三件事：第一，把 run 转成 `cancelled`；第二，把当前 streaming assistant message 收口成 `done`，保留已经输出的内容；第三，把当前还在 pending/running 的 tool 标成 `skipped`。这样用户看到的是“已经停止”，而不是按钮消失但消息还继续流。

`Fail stream` 是当前 Demo 的错误态入口。它模拟网络或协议层失败：run 进入 `failed`，assistant message 进入 `error`，pending/running tool 进入 `failed`。因为 `isRunCurrent` 只允许 `running / tooling` 的当前 run 继续写入，所以后续 mock chunks 会被丢弃。

当前进一步把 mock 发送细节抽成了 `streamAdapter.ts`。`startMockTextStream` 内部管理 timer，外部只拿到 `onChunk`、`onDone`、`onError` 和 `abort()`。

同时补了一个最小 `startFetchTextStream` 草稿。它用 `fetch` 读取 `ReadableStream`，通过 `TextDecoder` 解码 chunk，并用 `AbortController` 提供中断能力。这个函数目前没有接真实 URL，也没有被 App 调用，只是为了把未来 fetch stream 的协议边界先放出来。

后面接真实 SSE 或 fetch stream 时，可以把 adapter 的内部实现替换成 EventSource、fetch stream 或 `fetch-event-source` 的事件回调。前端主体状态不用推倒重来，重点是把真实 chunk 入口接到同一个 append message 逻辑上，并用 AbortController 或库提供的 abort 能力处理停止。

## 结合当前 Demo 的版本

当前实现：

- `mockAssistantChunks`
  - 模拟服务端分片返回。
- `streamAdapter.ts`
  - 暴露 `startMockTextStream`。
  - 暴露最小 `startFetchTextStream` 草稿。
  - 对 App 暴露 `onChunk`、`onDone`、`onError`、`abort()`。
  - 把 `setTimeout` 和 timer 清理细节收在 adapter 内部。
  - 把 `fetch + ReadableStream + TextDecoder + AbortController` 的未来边界放在同一层。
- `startMockAssistantStream(runId, assistantMessageId)`
  - 调用 `startMockTextStream`。
  - 每个 chunk 写入前检查 `isRunCurrent(runId)`。
  - 最后一个 chunk 后把 message 状态改成 `done`。
- `streamControllerRef`
  - 保存当前 stream controller。
  - Stop / Fail / Retry / Fail mock 时主动 `abort()` 当前 stream。
- `assistantMessage`
  - 提交时先创建空内容的 assistant message。
  - 初始状态是 `streaming`。
- `isGenerating`
  - 根据当前 run 是否 active，以及是否存在当前 run 的 streaming assistant message 派生。
- `handleStopGenerating`
  - 用户点击 `Stop generating` 时触发。
- `handleFailStream`
  - 用户点击 `Fail stream` 时触发 mock 错误。
  - 把当前 run 转成 `failed`。
  - 把 streaming assistant message 改成 `error`。
  - 把 pending/running tool 标成 `failed`。
- `cancelActiveRun`
  - 把 run 转成 `cancelled`。
  - 把 streaming assistant message 收口成 `done`。
  - 把 pending/running tool 标成 `skipped`。

## 追问与应对

追问：为什么不直接接真实 SSE？

回答：第 3 周第一步先验证前端状态模型。真实 SSE 只是 chunk 来源变了，前端仍然要处理 streaming message、stop、stale chunk 和错误态。先用 mock chunks 可以避免一开始被后端、网关、Nginx buffering 等问题干扰。

追问：为什么要抽 stream adapter？

回答：如果 App 直接写 `setTimeout` 或直接绑 EventSource，UI 状态和协议细节会耦合在一起。抽成 adapter 后，App 只关心 `onChunk / onDone / onError / abort`，后面从 mock chunks 换成真实 SSE 或 fetch stream 时，主要替换 adapter 内部实现。

追问：`startFetchTextStream` 现在算接入真实 SSE 了吗？

回答：不算。它只是 fetch stream 的 adapter 草稿，用来说明未来如何用 `fetch`、`ReadableStream.getReader()`、`TextDecoder` 和 `AbortController` 对接同一套 UI 状态。当前 Demo 仍然跑 mock chunks，没有真实后端 URL。

追问：Stop generating 和 cancel run 是一回事吗？

回答：在当前 Demo 里它们都落到 `cancelled`，因为都是用户主动终止当前 run。区别在入口：Stop generating 更贴近 Chat 流式输出，Cancel 是顶部 run 控制。后续如果产品要区分，可以在 event 层拆成不同事件，但底层都要阻止旧 chunk 继续写入。

追问：为什么停止后 message 状态改成 done，不是 error？

回答：用户主动停止不是系统错误。保留已生成内容，并把 message 从 `streaming` 收口，可以避免 UI 一直显示生成中。真实产品里也可以加 `cancelled` message 状态，但当前类型里先用 `done` 表示这条消息已经不再继续流。

追问：stream error 和 stop 有什么区别？

回答：stop 是用户主动终止，所以 run 是 `cancelled`，message 可以收口成 `done` 并保留已生成内容；stream error 是系统或网络失败，所以 run 是 `failed`，message 标成 `error`，tool 也进入失败态。两者都要阻止后续 chunks 写入。

追问：SSE 和 WebSocket 怎么选？

回答：如果只是服务端向前端持续推送 Agent 输出，SSE 足够，协议简单，也天然适合文本事件流。如果需要双向高频通信，比如实时协同编辑或客户端频繁向服务端发控制帧，再考虑 WebSocket。

追问：AbortController 解决什么？

回答：AbortController 解决的是网络请求层的中断；但即使网络中断了，前端也仍然需要 runId / requestId 校验，因为旧的异步回调、缓存事件或延迟任务仍可能晚到。

## 常见坑

- 每个 chunk 都新增一条 assistant message，导致 Chat 结构混乱。
- stop 只隐藏按钮，没有阻止后续 chunk append。
- 只做 AbortController，不做 runId 校验。
- UI 直接依赖 mock timer，后续替换真实 SSE 时改动面变大。
- 写了 fetch stream 草稿就误以为已经接入真实 SSE。
- 用户 stop 后 message 还一直显示 `streaming`。
- stream 失败后只改 message，不改 run 和 tool 状态。
- 直接接真实 SSE，前端状态模型还没想清楚。
- 把 SSE、WebSocket、fetch stream 混成一个概念。

## 不该怎么答

- 不要说“流式就是 setInterval 打字机效果”。
- 不要说“stop 只需要前端不显示 loading”。
- 不要说“有 AbortController 就不需要 stale chunk 防护”。
- 不要把当前 Demo 的 mock chunks 说成已经接入真实 SSE。
- 不要把用户主动 stop 说成系统 error。
- 不要把 adapter 抽取说成已经完成真实协议接入。
- 不要把 fetch stream 和 SSE 混为一谈；fetch stream 是读取响应体，SSE 是事件流协议。
