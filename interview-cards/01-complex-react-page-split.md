# 复杂 React 页面如何拆分

## 可能问法

- 你如何从 0 设计一个复杂 React 页面骨架？
- AI Agent 工作台这类页面怎么拆组件？
- 为什么不是把所有逻辑都写在一个 Chat 组件里？

## 60 秒回答骨架

我会先按用户任务流拆页面。这个 AI Code Review Workbench 分成 Chat、Tool Timeline、Diff Preview 三块：Chat 负责输入和模型回复，Timeline 负责展示 Agent 执行过程，Diff Preview 负责承接代码审查结果。

顶层 `App` 只做布局、顶层状态和数据分发，mock 数据集中在 `mockData`，避免展示组件混入业务数据。后续如果接 SSE、状态机、cancel/retry，也能从 `run` 这条主线继续扩展。

## 通用原则

复杂 React 页面拆分时，我一般先看 4 件事：

- 用户任务流：用户从哪里开始、在哪里看到过程、在哪里确认结果。
- 数据生命周期：哪些是短暂 UI 状态，哪些是业务状态，哪些来自服务端。
- 变化原因：哪些模块会因为同一个事件一起变化，哪些可以独立演进。
- 依赖方向：展示组件尽量依赖 props 和回调，业务控制逻辑放在更上层或专门的 controller/hook。

一个实用分层是：

- Page / Container：负责布局、数据装配、业务事件分发。
- Feature Component：负责一个业务区域，如 Chat、Timeline、Diff。
- UI Component：负责基础展示和交互，如 Toast、Badge、Button。
- Model / Mock / Service：负责类型、mock 数据、请求封装。

## 判断标准

- 只有一个组件内部使用的状态和行为，可以留在组件内。
- 兄弟组件都依赖的数据，上移到最近公共父级。
- 需要跨页面、跨 tab、长期保留的数据，再考虑全局 store 或服务端状态。
- 组件如果既处理输入、请求、状态机、渲染和错误恢复，说明边界过大，应该拆。
- 拆分不是越细越好；如果两个组件总是一起变化、props 传递很绕，可能应该合并或抽出业务 hook。

## 3 分钟深挖

拆组件不是按视觉区域机械拆，而是按职责和数据生命周期拆。Chat 处理用户输入和消息展示，Tool Timeline 处理过程透明化，Diff Preview 处理文件级结果审查。它们都属于同一次 `run`，但关注的数据不同。

第一版我会把数据模型先定义清楚：`Message`、`ToolCall`、`FileChange`、`PreviewState` 都带 `runId`，这样页面能表达“一次 Agent 任务”的完整链路。展示组件尽量只接收 props 和回调，不直接知道数据来源。比如 `ChatPanel` 只知道 messages 和 `onSubmitMessage`，不负责创建 run，也不负责 tool 状态。

这样做的好处是后续演进比较自然：第 2 周可以把 `run.status` 做成状态机；第 3 周可以把 assistant message 替换成 SSE chunks；第 4 周可以让 tool timeline 随事件更新；第 7 周可以让 diff 和 preview 联动。

## 结合当前 Demo 的版本

当前 Demo 已经有：

- `App.tsx`：工作台布局、message 顶层状态、submit handler。
- `ChatPanel.tsx`：输入、展示 message、提交回调。
- `ToolTimeline.tsx`：展示 tool call 状态。
- `DiffPreview.tsx`：展示文件列表和 mock diff。
- `RunStatusBadge.tsx`：展示 `run.status` 的业务文案。
- `Toast.tsx`：手写基础反馈组件。

## 追问与应对

追问：为什么 `message` 不放在 `ChatPanel` 内？

回答：Agent run 不只是 Chat 消息，后续 tool call、diff、preview、error 都要跟同一个 run 对齐。message 放在上层更方便统一接 SSE、处理 stale response、cancel/retry。

追问：什么时候需要引入全局状态？

回答：当 Chat、Timeline、Diff、Preview 都需要读写同一份 run 数据，或者跨路由保留会话时，再考虑 Zustand 这类 store。当前第 1 周只做骨架，本地状态足够。

追问：容器组件和展示组件怎么区分？

回答：容器组件关心数据来源、业务事件和状态组合；展示组件关心怎么把 props 渲染出来，以及把用户动作通过 callback 交出去。比如当前 `App` 更像容器，`Toast` 是展示组件，`ChatPanel` 介于两者之间，但它没有直接创建 run 或处理 SSE。

追问：如何避免拆分后 props 传得很乱？

回答：先确认状态是否放在合适层级。如果很多不相关组件都需要同一份状态，可以抽业务 hook 或 store；如果只是层级太深，可以用组合模式或局部 context。但不要一开始为了省 props 就全局化。

## 常见坑

- 按视觉区域拆，却忽略数据流，导致组件之间互相调用。
- 展示组件偷偷发请求或改全局状态，后续难测试。
- 容器组件无限膨胀，所有业务逻辑都堆在一个文件里。
- 过早抽象通用组件，真实需求还没稳定就背上维护成本。
- 只考虑 happy path，没有为 loading、error、empty、cancel、retry 留边界。

## 不该怎么答

- 不要说“按页面左右栏随便拆”。
- 不要说“组件越细越好”。
- 不要一上来就引入复杂状态库或微前端。
- 不要把当前 mock 交互包装成真实 SSE。
