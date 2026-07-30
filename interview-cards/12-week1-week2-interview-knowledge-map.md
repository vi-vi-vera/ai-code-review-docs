# 第 1-2 周知识点面试版：复杂页面、状态建模与竞态

## 使用场景

用于回答：

- 复杂 React 页面你怎么拆？
- 状态应该放在父组件、子组件还是全局 store？
- 为什么不用多个 boolean 管状态？
- AI Chat / Tool / Diff 多异步状态如何避免竞态？

## 1. 复杂页面为什么这么拆？

### 60 秒回答

我拆复杂页面时不会先按视觉块切组件，而是先看业务域和状态边界。AI Code Review Workbench 里，一次 review run 会同时影响用户输入、AI 回复、工具执行过程和 diff 结果，所以我把页面拆成 Chat、Tool Timeline、Diff Preview 三个区域。

`App` 作为容器组件，负责持有跨区域共享的 run、messages、toolCalls；`ChatPanel`、`ToolTimeline`、`DiffPreview` 更偏展示和局部交互。这样做的好处是：业务主线在顶层清楚，组件内部职责也不会混在一起。

### 深挖回答

复杂页面拆分的核心不是“组件越小越好”，而是让数据流和职责边界清楚。Chat 的核心是输入和消息展示，Tool Timeline 的核心是过程透明化，Diff Preview 的核心是代码结果展示。它们都属于同一次 run，所以需要顶层 run 作为主线。

如果把状态分散在三个组件里，每个组件都自己判断 loading、failed、done，就很容易出现 Chat 已经取消但 Timeline 还在 running，或者 Diff 认为可以 review 但 run 还没完成的状态不一致。

### 不该怎么答

- 不要说“我就是按页面三栏拆组件”。
- 不要只讲 UI 结构，不讲状态和业务边界。
- 不要把所有状态都塞到子组件内部。

## 2. 状态为什么放在 App，而不是各组件内部？

### 60 秒回答

我的判断标准是：如果一个状态会影响多个区域，就上移到共同父级；如果只服务一个组件内部交互，就留在本地。

当前 Demo 里，`activeRun`、`chatMessages`、`activeToolCalls` 都放在 `App`，因为 run 状态会同时影响 Chat、Tool Timeline、顶部按钮和后续 Diff 展示。相反，输入框的 `draftMessage` 只影响 ChatPanel，所以留在 ChatPanel 内部。

### 深挖回答

状态放置不是越集中越好，也不是越局部越好。关键看状态的消费者是谁、更新入口在哪里、是否需要保持一致。

比如 `canCancel`、`canRetry` 不是单独存的 state，而是从 `activeRun.status` 派生出来。这样 failed 后自然只展示 Retry，running/tooling 时才展示 Cancel，不会出现按钮状态和 run 状态不一致。

### 不该怎么答

- 不要说“为了方便就都放 App”。
- 不要把所有状态都上全局 store。
- 不要重复存 `isLoading / canCancel / canRetry`，如果它们能从 run 推导出来。

## 3. 为什么 run.status 比多个 boolean 更好？

### 60 秒回答

多个 boolean 很容易产生非法组合，比如 `isLoading=true`、`isDone=true`、`hasError=true` 同时存在。对一次 Agent run 来说，主状态应该互斥，所以我用 `RunStatus` 表达 `running / tooling / done / failed / cancelled`。

后面我把状态转移抽成 `transitionRun(run, event)`，让 handler 不直接散落修改 status。handler 负责编排用户事件和副作用，状态机函数负责判断当前状态遇到事件后能不能转移。

### 深挖回答

状态机的价值不是形式感，而是减少非法状态。比如 `done / failed / cancelled` 都是终态，旧 callback 不应该再把它改回 running 或继续 append chunk。

`transitionRun` 是纯函数，所以可以用 Vitest 覆盖合法和非法转移，例如 `running -> failed` 允许，但 `done -> failed` 不允许，应该返回原 run。这样状态规则不是只靠手动点击验证，而是有可测试的边界。

### 不该怎么答

- 不要说“boolean 也能做，只是我喜欢 status”。
- 不要只列状态名，不解释互斥和非法组合。
- 不要让每个 handler 随便写 `status = xxx`。

## 4. 为什么 cancel / abort 之外还要 runId 校验？

### 60 秒回答

因为异步回调返回时，页面状态可能已经变了。用户可能已经 cancel，也可能 retry 生成了新 run。如果旧 run 的 assistant chunk 或 tool callback 继续写 UI，就会污染新 run。

所以当前 Demo 里，每个延迟 callback 写入前都会检查 `isRunCurrent(runId)`。它不只判断 run id 是否匹配，还要求当前 run 仍然处于 `running / tooling`。这样 `done / failed / cancelled` 这些终态不会再被旧 callback 修改。

### 深挖回答

AbortController 解决的是“尽量中断网络请求”，但它不能替代身份校验。因为不是所有异步任务都能被真正中断，已经排队的 callback、timer、缓存事件、或者服务端晚到的事件仍可能触发。

因此我会同时做两层防护：第一层是业务状态进入 cancelled/failed 后主动 abort 或停止后续流程；第二层是每次写 UI 前都检查 runId 和当前状态。这样即使 abort 没完全生效，旧事件也写不进当前 UI。

### 不该怎么答

- 不要说“取消请求后旧响应就不会来了”。
- 不要说“有 AbortController 就够了”。
- 不要只防 Chat，忘了 Tool Timeline / Diff / Preview 也可能被旧事件污染。

## 5. 一分钟串联版

AI Agent 前端的复杂点不是单个 Chat 组件，而是一次 run 会同时影响消息流、工具状态、文件 diff 和预览结果。所以我会先用实体和状态建模，把 `Run / Message / ToolCall / FileChange` 建出来，再用顶层 `run.status` 串起页面。

页面拆分上，App 做容器和状态编排，Chat、Tool Timeline、Diff Preview 做具体展示。状态上，跨区域共享的 run/messages/toolCalls 放在 App，输入框 draft 这种局部状态留在 ChatPanel。

为了避免多个 boolean 造成非法组合，我用 `RunStatus` 和 `transitionRun` 表达状态机。为了避免旧请求污染新 UI，每个 assistant chunk 或 tool callback 写入前都会校验 runId 和当前 run 是否仍然 active。这样 cancel、retry、failed、done 都有清楚的状态边界。

## 6. 自测题

1. 如果 Chat 已经 Retry，但旧 run 的 assistant chunk 又返回了，应该怎么处理？
2. 为什么 `canRetry` 不应该单独存成 state？
3. 如果一个状态只影响输入框 textarea，应该放在哪里？
4. `done -> failed` 是否应该允许？为什么？
5. 为什么状态机函数适合写单测？

## 7. 本卡对应 Demo 证据

- `A-todos/ai-code-review-workbench/src/App.tsx`
- `A-todos/ai-code-review-workbench/src/types.ts`
- `A-todos/ai-code-review-workbench/src/runViewState.ts`
- `A-todos/ai-code-review-workbench/src/runStateMachine.ts`
- `A-todos/ai-code-review-workbench/src/runStateMachine.test.ts`
- `A-todos/ai-code-review-workbench/src/components/ChatPanel.tsx`
- `A-todos/ai-code-review-workbench/src/components/ToolTimeline.tsx`
- `A-todos/ai-code-review-workbench/src/components/DiffPreview.tsx`
