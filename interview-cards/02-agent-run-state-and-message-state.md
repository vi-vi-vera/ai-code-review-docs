# Agent Run 顶层状态与 Message 状态上移

## 可能问法

- 为什么 Agent 页面需要 `run.status`？
- Chat 消息状态应该放在哪一层？
- 多个组件如何避免状态不一致？
- 后续接 SSE 时，你准备怎么演进当前实现？

## 60 秒回答骨架

Agent 页面比普通 Chat 更需要顶层 run 状态，因为一次任务不只是消息生成，还包括 tool call、文件变更、preview 刷新和失败恢复。`run.status` 可以作为页面的主状态信号，驱动 Chat 是否 streaming、Timeline 是否 tooling、Diff 是否可确认。

我没有把 message 列表放在 `ChatPanel` 内部，而是放在 `App` 层。`ChatPanel` 只负责输入展示，通过 `onSubmitMessage` 把用户意图交给上层。这样后续接 SSE 时，上层可以统一追加 user message、assistant chunks、tool call 和错误状态，避免多个组件维护不一致的数据。

## 通用原则

React 状态设计可以先按来源和生命周期分层：

- 本地 UI 状态：输入框 draft、展开折叠、Toast、当前 hover。
- 页面业务状态：当前 run、messages、tool calls、file changes。
- 服务端状态：历史会话、用户配置、权限、持久化记录。
- 派生状态：是否 loading、是否可 retry、是否可 confirm、当前选中文件是否有 diff。

状态放置的基本原则是：放在能满足使用范围的最低公共层级。不是默认全局，也不是默认塞进子组件。

还要区分原始状态和派生状态。比如 `run.status` 可以是原始状态，`canRetry = status === 'failed' || status === 'cancelled'` 更适合派生计算，不应该到处存一份。

## 判断标准

- 只有组件自己用：放组件内部，比如 textarea draft。
- 父子组件共享：放父组件，通过 props 和 callback 传递。
- 兄弟组件共享：上移到最近公共父级。
- 跨页面或跨模块共享：考虑 Zustand、Redux、Context 或服务端状态管理。
- 后端是权威源：前端可以做乐观状态，但最终要能被服务端状态校正。
- 能从已有状态算出来：优先计算，不重复存储。

## 3 分钟深挖

当前 Demo 里 `currentRun` 有 `id` 和 `status`，并通过 `RunStatusBadge` 展示。这个设计的目的不是为了一个 badge，而是先建立顶层状态入口。后续状态机可以从 `idle -> running -> tooling -> running -> done` 演进，也可以覆盖 `failed`、`cancelled`。

message 状态上移的原因是：消息流会影响其他区域。比如 assistant 回复里可能触发 tool call，tool call 结果又可能生成 file change，file change 会影响 diff preview。如果 message 完全藏在 `ChatPanel` 内部，后面接 SSE 时就很难让 Timeline 和 Diff 同步更新。

现在的 `handleSubmitMessage` 会在用户提交后追加一条 user message 和一条 mock assistant message。这仍然是 mock，但它已经模拟了“一次用户动作产生多条领域事件”的结构。第 3 周接 SSE 时，可以把同步 mock assistant 替换成流式 chunk 追加。

## 结合当前 Demo 的版本

当前实现：

- `messages` 初始数据来自 `mockData.ts`。
- `App.tsx` 用 `useState<Message[]>` 持有 `chatMessages`。
- `ChatPanel` 通过 `onSubmitMessage(content)` 把输入交给上层。
- `handleSubmitMessage` 追加 user message 和 mock assistant message。
- `RunStatusBadge` 根据 `RunStatus` 展示业务文案。

## 追问与应对

追问：现在为什么不用 Zustand？

回答：当前还在第 1 周骨架阶段，只有 `App` 和三个子组件，本地状态更直接。等状态跨更多组件、接入 SSE、cancel/retry、file change 联动后，再把 run controller 或 store 抽出来。

追问：怎么防止旧请求覆盖新状态？

回答：后续每条 message、tool call、file change 都带 `runId`。处理 SSE chunk 时先校验 chunk 的 `runId` 是否等于当前 active run，不匹配就丢弃，避免 stale response 写回当前页面。

追问：状态上移会不会导致 App 越来越大？

回答：会，所以状态上移只是第一步。等业务逻辑开始复杂，比如接入 SSE、cancel/retry、tool call 更新，我会把 run 相关逻辑抽成 `useRunController` 或 store slice，让 `App` 继续保持装配层，而不是变成所有逻辑的堆放处。

追问：怎么处理 optimistic update 和失败回滚？

回答：先明确哪些操作可以乐观。比如提交 user message 可以先展示，但 confirm apply 这类修改文件的操作要有明确 pending 和失败回滚。状态里需要保留 request/run id、前一个状态或可重算的数据，失败时显示错误并恢复到可重试状态。

## 常见坑

- Duplicate state：同一个状态在多个地方各存一份，最终不一致。
- Derived state 乱存：`status`、`isDone`、`canRetry` 多份字段互相打架。
- Stale response：旧请求或旧 SSE chunk 回来覆盖新 run。
- 展示组件知道太多业务细节，最后变成隐式 controller。
- 过早全局化：页面还很小就上复杂 store，增加调试成本。
- 只处理成功态，没有明确 failed、cancelled、timeout、retry 的状态边界。

## 不该怎么答

- 不要说“状态放哪里都行”。
- 不要让 `ChatPanel` 同时负责输入、run 创建、SSE、tool call 和 diff。
- 不要把当前 mock assistant 回复说成真实模型响应。
