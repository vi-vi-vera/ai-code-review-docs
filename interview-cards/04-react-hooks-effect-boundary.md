# React Hooks 与 Effect 边界

## 可能问法

- Hook 是什么？和 state 有什么区别？
- 自定义 hook 什么时候该抽，什么时候不该抽？
- `useEffect` 应该用来做什么？
- 为什么提交消息应该放在 event handler，而不是 `useEffect`？
- 如何判断状态应该放在子组件、父组件还是 store？

## 60 秒回答骨架

Hook 是函数组件使用 React 能力的函数。`state` 是某个时刻的值，hook 是管理状态、派生逻辑或副作用的机制。比如 `useState` 让组件拥有状态，自定义 hook 可以把一组状态逻辑封装起来复用。

当前 Demo 里，我把状态分成本地 UI 状态、页面业务状态和派生状态。`draftMessage` 是输入框本地状态，放在 `ChatPanel`；`chatMessages` 是页面业务状态，放在 `App`；提交消息是用户动作，所以放 event handler，不用 `useEffect`；`runViewState` 能从 `run.status` 推导，不重复存储；`useToggle` 内部仍然用 `useState`，只是封装 Toast 显隐这种二值 UI 状态。

## 通用原则

- Hook 是使用 React 能力的函数，不是 UI 组件。
- State 是值，hook 是管理或使用这些值的机制。
- 自定义 hook 复用的是状态逻辑，不是复用 DOM 结构。
- 用户主动触发的动作优先放 event handler。
- `useEffect` 用来同步外部系统，不是业务流程编排的默认工具。
- 能从已有状态算出来的值，不要再放一份 state。

## 判断标准

- 只有组件自己用：放组件内部，比如输入框 draft。
- 兄弟组件或多个区域要用：上移到最近公共父级。
- 多页面共享、长期保留、需要跨模块读写：再考虑 store。
- 点击、提交、输入等用户动作：优先 event handler。
- 请求、订阅、timer、SSE、WebSocket、DOM/第三方库：考虑 `useEffect`。
- 一段状态逻辑在多个地方复用，或者组件被逻辑撑大：考虑自定义 hook。

## 3 分钟深挖

`useState` 和自定义 hook 不是同一层东西。`useState` 是 React 提供的基础 hook，用来创建状态；自定义 hook 是基于 `useState`、`useEffect` 等基础 hook 封装出来的复用逻辑。

当前 Demo 里的 `useToggle` 就是一个很小的自定义 hook。它内部仍然用 `useState`，但对外暴露 `value`、`toggle`、`setTrue`、`setFalse`。它适合管理 Toast、Dialog、Dropdown、Panel 这类打开/关闭状态。这里用 hook 不是因为必须，而是为了练习把可复用的二值 UI 状态逻辑抽出来。

`useEffect` 的边界要特别小心。它适合同步 React 外部系统，比如建立 SSE 连接、订阅事件、启动 timer、调用第三方 DOM API。当前 Chat submit 是用户提交这个明确动作，所以放在 `handleSubmitMessage` 里更直接。如果用 effect 去监听某个 state 再追加 message，触发条件会变隐式，也更容易出现重复提交。

派生状态也不应该滥用 `useState`。比如 `runViewState` 里的 `canRetry`、`canCancel`、`isActive` 都能从 `run.status` 算出来，所以用 `getRunViewState(currentRun)` 直接计算。这样不会出现 `run.status` 和 `canRetry` 不一致。

## 结合当前 Demo 的版本

当前实现：

- `ChatPanel.tsx`
  - `draftMessage` 放在组件内部。
  - textarea 是受控组件，`value` 来自 state，`onChange` 更新 state。
  - `handleSubmit` 是 form submit 的事件 handler。
- `App.tsx`
  - `chatMessages` 放在上层，统一追加 user message 和 mock assistant message。
  - `handleSubmitMessage` 是用户动作对应的业务 handler。
  - `toastMessage` 管内容，`useToggle` 管 Toast 显隐。
  - `runViewState` 从 `currentRun` 派生。
- `useToggle.ts`
  - 封装二值 UI 状态：打开、关闭、切换。

## 追问与应对

追问：为什么 `draftMessage` 不放到 `App`？

回答：它只是输入框本地 UI 状态，只有 `ChatPanel` 关心。提交后有业务意义的是 content，这时再通过 `onSubmitMessage` 交给上层。

追问：为什么 `chatMessages` 放在 `App`？

回答：message 后续会和 assistant chunks、tool calls、file changes、run status 属于同一次 run。放在上层方便统一接 SSE 和处理竞态。

追问：为什么提交消息不用 `useEffect`？

回答：提交是用户动作，触发时机明确，放 event handler 更直接。`useEffect` 更适合同步外部系统，比如后续打开 SSE 或订阅事件。

追问：为什么这里要抽 `useToggle`？

回答：当前用 `useState` 也可以。抽 `useToggle` 是因为显隐状态很常见，Toast、Dialog、Dropdown 都能复用这组打开、关闭、切换逻辑。它不是业务状态，不应该放全局 store。

追问：什么时候不该抽自定义 hook？

回答：如果只是单个组件里一行 `useState`，且没有复用和复杂逻辑，抽 hook 反而会增加理解成本。自定义 hook 应该让边界更清楚，而不是为了显得高级。

## 常见坑

- 把 effect 当成“监听状态变化后做业务逻辑”的默认工具。
- 在 effect 里更新由同一组依赖推导出的 state，造成重复渲染或循环。
- 把能计算出来的派生状态重复存进 state。
- 自定义 hook 里偷偷做太多业务副作用，调用方看不出发生了什么。
- 为了复用 UI 而抽 hook；hook 复用的是逻辑，UI 复用应该抽组件。
- 过早全局化，把本地 UI 状态放进 store。

## 不该怎么答

- 不要说“hook 就是 state”。
- 不要说“所有状态变化都用 useEffect 监听”。
- 不要说“自定义 hook 越多越好”。
- 不要把当前 Demo 说成已经有 SSE effect；目前只是为后续 SSE 留边界。
