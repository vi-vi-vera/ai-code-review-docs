# AI Code Review Workbench：5 分钟 Demo 演示脚本

## 使用场景

用于：

- 面试官要求“介绍一下你的作品集 Demo”。
- 作品集演示环节。
- 第 12 周综合模拟面试。

目标：

- 5 分钟内讲清楚产品目标、核心流程、关键技术、边界和可追问点。
- 不逐个解释 UI。
- 不把 Demo 说成完整 IDE 或生产系统。

## 演示前准备

本地启动：

```bash
cd A-todos/ai-code-review-workbench
npm run dev -- --host 0.0.0.0 --port 5173
npm run dev:server
```

推荐打开：

- 前端页面：`http://127.0.0.1:5173`
- 浏览器 Network 面板。
- Demo README，备用展示一键跑和排查路径。

如果是远程 workspace，使用：

```text
http://<workspace-host>:5173
```

## 5 分钟时间轴

### 0:00-0:30 一句话定位

屏幕动作：

- 打开 Demo 首页。
- 展示三栏布局：Chat、Tool Timeline、Diff Preview。

讲解词：

> 这是一个 AI Code Review Workbench，目标不是做完整 IDE，而是展示 AI Agent 类前端的核心闭环：用户提交 review 请求后，系统流式返回 assistant 分析和 tool status，同时展示结构化 findings、文件 diff、preview，并支持 cancel、retry、apply/reject。
>
> 我主要想证明几件事：流式体验、工具过程可见、文件变更可确认、状态能收口、问题能排查。

不要说：

- “这是完整的代码审查平台。”
- “这里已经接了真实模型和真实 patch apply。”

### 0:30-1:20 核心用户流程

屏幕动作：

- 在 Chat 输入框提交一条 review 请求。
- 观察 assistant message 开始 streaming。
- 指一下顶部 run 状态。

讲解词：

> 用户输入 review 请求后，前端会创建一次 run，并请求后端 `/api/chat`。后端通过 SSE 推送 `run_created / tool_status / message_delta / done / error` 这些事件。
>
> 前端收到事件后，不是简单把文本塞到页面里，而是按 run id 更新 Chat、Tool Timeline、Diff 和 Preview。这样 cancel、retry、失败和旧响应都能统一收口。

要点：

- 点名 `Run`。
- 点名 SSE event。
- 点名 run id。

### 1:20-2:20 三个关键能力

屏幕动作：

- 指 Chat 中正在追加的 assistant message。
- 指 Tool Timeline 的 pending/running/success/failed/skipped。
- 切到 Diff Preview，展示 file list、diff、structured findings。

讲解词：

> 第一个关键能力是流式 Chat。message delta 会追加到同一条 assistant message，done 后从 streaming 变成 done，stop 或 error 时也会进入明确终态。
>
> 第二个是 Tool Timeline。AI 执行过程可能很长，如果只展示 spinner，用户不知道卡在哪里。所以我把 tool call 做成 pending、running、success、failed、skipped 这些状态，并展示摘要和 details。
>
> 第三个是文件变更闭环。AI 生成的修改不是一段字符串，而是 `FileChange` 实体，可以展示文件树、diff、structured findings 和 preview。用户可以 apply 或 reject。

不要展开太久：

- 不要逐个解释每个 finding。
- 不要逐个解释每个 tool mock 文案。

### 2:20-3:20 状态、协议和安全边界

屏幕动作：

- 演示 Stop generating 或 Cancel。
- 演示 Retry。
- 打开 apply confirm modal 或指向 LLM safety panel。

讲解词：

> 这个 Demo 的核心不是 UI，而是状态一致性。我把 `Run` 作为中心实体，`Message`、`ToolCall`、`FileChange` 都挂在 run 下。`PreviewState` 独立维护，因为 run done 不代表 preview ready，用户 apply 文件后 run 不一定重跑，但 preview 可能需要 refresh。
>
> 协议上，前端不能直接把 network chunk 当 JSON parse，因为一个 chunk 可能是不完整 frame，也可能包含多个 frame。所以我抽了 SSE parser，等完整 frame 后再 parse。所有事件都带 run id，前端消费前先校验，cancel/retry 后旧事件不能写进新 run。
>
> 安全上，LLM 输出本质是外部输入，渲染前要 sanitize；apply 文件这类敏感操作要 confirm，但真正权限必须由后端校验。Preview 如果用 iframe 和 postMessage，也要校验 origin、source、type、payload 和 previewId。

要点：

- `Run` 中心实体。
- `PreviewState` 独立。
- SSE parser。
- stale response 防护。
- sanitize / confirm / backend permission。
- postMessage validator。

### 3:20-4:20 测试、排查和生产边界

屏幕动作：

- 打开 README 的 Quality Checks / Troubleshooting。
- 或打开 Network，指出 `/api/chat` 和 `/api/health`。

讲解词：

> 质量上，我没有去测模型输出具体文本，而是优先测状态和协议边界，比如 run state machine、stream abort、SSE parser、structured parser、postMessage validator 和 sanitize。
>
> 排查上，README 里沉淀了一键本地跑、health check、SSE curl、Cancel 验证，以及三类 checklist：页面打不开、AI 一直转圈、SSE 断线或不实时。线上排查时会用 request id 串请求链路，用 run id 串 AI 任务生命周期。
>
> 当前后端是最小 Node SSE backend + 内存 Map，目的是证明闭环。生产系统会继续补数据库、权限、event buffer、真实 sandbox、Redis、监控和部署配置。

不要说：

- “现在已经是生产级后端。”
- “health endpoint 能证明全链路健康。”
- “README checklist 等于完整监控平台。”

### 4:20-5:00 总结和可追问点

屏幕动作：

- 回到 Demo 页面三栏。
- 简单指 Chat、Timeline、Diff Preview。

讲解词：

> 总结一下，这个 Demo 不是为了做完整 IDE，而是用一个最小闭环展示 AI 产品型前端的关键能力：流式 Chat、工具过程可见、文件变更可确认、状态一致性、安全边界、性能风险和线上排查。
>
> 如果继续深入，可以从几个方向追问：第一是系统设计，为什么用 Run 作为中心实体；第二是流式协议，SSE 和 WebSocket 怎么取舍；第三是安全，LLM 输出和敏感操作怎么收口；第四是性能，长消息、长日志、长 diff 怎么优化；第五是生产排查，AI 一直转圈或 SSE 断线怎么定位。

## 3 分钟压缩版

> 这是一个 AI Code Review Workbench，目标不是完整 IDE，而是展示 AI Agent 类前端的核心闭环。用户提交 review 请求后，系统创建一次 run，通过 SSE 流式返回 assistant message、tool status、structured findings、done/error。前端用 Chat 展示流式消息，用 Tool Timeline 展示 AI 正在做什么，用 Diff Preview 展示文件级修改和 preview，并支持 cancel、retry、apply/reject。
>
> 这个 Demo 的核心是状态一致性。我以 `Run` 为中心，`Message`、`ToolCall`、`FileChange` 都挂在 run 下，`PreviewState` 独立维护，因为 run done 不代表 preview ready。前端消费 SSE 时不会直接 parse network chunk，而是等完整 frame 后再 parse，并且所有事件都校验 run id，防止 cancel/retry 后旧事件污染当前 UI。
>
> 质量上，我重点处理几类边界：LLM 输出按外部输入处理，需要 sanitize；敏感操作需要 confirm，但后端做真实权限校验；iframe preview/postMessage 要校验 origin、source、type、payload 和 previewId；测试优先覆盖状态机、stream abort、parser、validator、sanitize；排查时用 request id / run id 串浏览器 Network、SSE event 和后端日志。
>
> 当前 Demo 用最小 Node SSE backend 和内存 Map 打通闭环，生产会补数据库、权限、event buffer、真实 sandbox、Redis、监控和部署配置。

## 5 分钟口述验收通过版

> 这是一个 AI Code Review Workbench。目标不是做完整 IDE，而是展示 AI Agent 类前端的核心闭环：用户提交 review 请求后，系统流式返回 assistant 分析和 tool status，同时展示结构化 findings、文件 diff、preview，并支持 cancel、retry、apply/reject。
>
> 用户输入 review 请求后，前端会创建一次 run，并请求后端 `/api/chat`。后端通过 SSE 推送 `run_created / tool_status / message_delta / done / error`。前端收到事件后，不是简单把文本塞进页面，而是按 run id 更新 Chat、Tool Timeline、Diff 和 Preview。这样 cancel、retry、失败和旧响应都能统一收口。
>
> 我重点展示三块能力。第一是流式 Chat，message delta 会追加到同一条 assistant message，done 后从 streaming 变成 done，stop 或 error 时进入明确终态。第二是 Tool Timeline，AI 执行过程可能很长，如果只展示 spinner，用户不知道卡在哪里，所以 tool call 会有 pending、running、success、failed、skipped 等状态。第三是文件变更闭环，AI 生成的修改不是一段字符串，而是 `FileChange` 实体，可以展示文件树、diff、structured findings 和 preview，用户可以 apply 或 reject。
>
> 这个 Demo 的核心其实不是 UI，而是状态一致性。我把 `Run` 作为中心实体，`Message`、`ToolCall`、`FileChange` 都挂在 run 下。`PreviewState` 单独维护，因为 run done 不代表 preview ready，用户 apply 文件后 run 不一定重跑，但 preview 可能需要 refresh。
>
> 协议上，前端不能直接把 network chunk 当 JSON parse，因为一个 chunk 可能是不完整 frame，也可能包含多个 frame。所以我抽了 SSE parser，等完整 frame 后再 parse。所有事件都带 run id，前端消费前先校验，cancel/retry 后旧事件不能写进新 run。
>
> 安全上，LLM 输出本质上是外部输入，渲染前要 sanitize；apply 文件这类敏感操作要 confirm，但真正权限必须由后端校验。Preview 如果用 iframe 和 postMessage，也要校验 origin、source、type、payload 和 previewId。
>
> 质量上，我没有去测模型输出具体文本，而是优先测状态和协议边界，比如 run state machine、stream abort、SSE parser、structured parser、postMessage validator 和 sanitize。排查上，README 里沉淀了一键本地跑、health check、SSE curl、Cancel 验证，以及页面打不开、AI 一直转圈、SSE 断线这些 checklist。线上排查时会用 request id 串请求链路，用 run id 串 AI 任务生命周期。
>
> 当前后端是最小 Node SSE backend 和内存 Map，目的是证明闭环。生产系统会继续补数据库、权限、event buffer、真实 sandbox、Redis、监控和部署配置。总结一下，这个 Demo 不是完整 IDE，而是用一个最小闭环展示 AI 产品型前端的关键能力：流式体验、工具过程可见、状态一致性、安全确认、性能风险和线上排查。

## 90 秒电梯版

> 这是一个 AI Code Review Workbench，用来展示 AI Agent 类前端的最小闭环。用户提交 review 后，后端通过 SSE 流式返回 assistant message 和 tool status，前端用 Chat、Tool Timeline、Diff Preview 展示分析过程、工具过程和文件变更，并支持 cancel、retry、apply/reject。
>
> 我把 `Run` 作为中心实体，`Message`、`ToolCall`、`FileChange` 都挂在 run 下，`PreviewState` 独立维护。所有 SSE 事件都带 run id，前端消费前校验，避免旧响应覆盖新状态。
>
> 这个 Demo 重点体现流式体验、状态一致性、安全确认和排查能力。LLM 输出要 sanitize，敏感操作要 confirm，postMessage 要校验，README 里也有一键跑、health check、SSE curl 和排查 checklist。它不是完整 IDE，而是一个可演示的 AI 产品前端能力闭环。

## 面试官常见追问入口

### 为什么用 SSE，不用 WebSocket？

当前主要是服务端向前端单向推送生成结果，SSE 更简单、HTTP 友好、Demo 更容易闭环。WebSocket 更适合高频双向协作，比如多人编辑、实时控制、客户端频繁发事件。

### 为什么 Run 是中心实体？

一次 AI review 会产生 message、tool call、file change、finding 和 preview 变化。Run 能把这些产物归属到同一个任务下，也能支持 cancel、retry、stale response 防护和 requestId/runId 排查。

### 这个 Demo 能生产用吗？

不能直接生产用。当前是作品集 Demo，用 mock 数据和最小 Node SSE backend 证明核心闭环。生产需要补数据库、项目权限、event buffer、真实 sandbox、限流、监控、部署配置和安全审计。

### 你怎么证明质量？

不测模型具体输出，而是测状态和协议边界：run state machine、stream abort、SSE parser、structured parser、postMessage validator、sanitize。因为 AI 输出天然不稳定，单测应该覆盖确定性逻辑。

### AI 一直转圈你怎么查？

先看前端 run/message 状态，再看 Network 里 `/api/chat` 是否建立、是否收到 `run_created/message_delta/done/error`，再用 requestId/runId 查后端日志，看 run 是否卡在 tool/model、是否超时、是否 client disconnect，最后看代理层是否 buffering。

## 练习检查清单

- 30 秒内能讲清 Demo 是什么。
- 5 分钟内不逐个解释 UI。
- 至少点名一次 `Run`。
- 至少点名一次 SSE event。
- 至少点名一次 stale response 防护。
- 至少点名一次 sanitize / confirm / backend permission。
- 至少点名一次 requestId / runId 排查。
- 明确说当前不是完整 IDE，也不是生产后端。
- 能自然引出 QPilot 项目故事。
