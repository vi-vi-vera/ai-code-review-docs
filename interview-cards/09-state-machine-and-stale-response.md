# 状态机与 Stale Response 防护

## 可能问法

- Chat / tool / diff / preview 多状态如何同步？
- AI Chat 旧请求返回覆盖新状态怎么防？
- cancel / retry 应该如何设计？
- 为什么不用多个 boolean 管状态？
- retry 为什么要生成新的 run id？

## 60 秒回答骨架

AI Agent 页面我会用顶层 `run.status` 做主线，而不是用多个 boolean 拼状态。因为一次 run 会同时影响 Chat、Tool Timeline、Diff Preview，状态必须有统一来源。

当前 Demo 里，`activeRun` 是当前任务，`RunStatusBadge` 展示状态，`getRunViewState(activeRun)` 从 `run.status` 派生 `canCancel`、`canRetry`、`isActive`。Cancel 会把当前 run 置为 `cancelled`，Retry 会创建新的 run id 并进入 `running`。

同时，Tool Timeline 不再只展示静态 mock，而是跟随一次 run 推进：提交后先重置为 `pending`，再进入 `tooling`，第一个 tool 从 `running` 到 `success`。也可以通过 `Fail mock` 手动把 run 打到 `failed`，验证失败后只允许 retry，旧 assistant 回复和旧 tool 状态回调不能再写入当前 UI。

后面我把 run 状态转移抽成了 `transitionRun(run, event)`。Handler 负责响应用户操作、追加消息、启动 mock timeout；状态机函数负责判断当前状态遇到事件后能不能转移，以及转到哪里。

因为 `transitionRun` 是纯函数，所以我给它补了最小单测，覆盖合法转移和非法转移。这样状态机规则不只依赖页面点击验证。

## 60 秒口述版

AI Agent 页面里，我会先把一次任务抽象成 `Run`，用 `run.status` 做主状态，而不是用很多 boolean 去拼。因为一次 run 会同时影响 Chat、Tool Timeline、Diff 和 Preview，如果状态源分散，很容易出现 loading、failed、done 同时存在的矛盾状态。

在实现上，我会从 `run.status` 派生 `canCancel`、`canRetry` 这类 UI 能力；用户 cancel 后 run 进入 `cancelled`，retry 时生成新的 run id。所有异步回调写状态前，都要先检查自己的 run id 是否还是当前 active run，并且当前 run 是否仍在 running 或 tooling。

后面我会把状态转移收敛到 `transitionRun(run, event)` 这种纯函数里，用单测覆盖合法和非法转移。这样 handler 负责 UI 副作用，状态机负责生命周期规则，旧响应也不会把新 run 的 UI 污染掉。

## 通用原则

- 用显式状态机表达互斥状态，不用多个 boolean 组合。
- 操作能力从状态派生，不重复存储。
- 每次异步请求或流式事件都要带 request id / run id。
- 异步回调写状态前，先检查自己是否仍属于当前 active run。
- cancel 不只是改 UI，还要阻止旧回调继续写入。
- failed / cancelled / done 都是当前 run 的终态，旧回调不应该继续写入。
- retry 应该开启新的 run 语义，避免和旧 run 的事件混在一起。
- handler 不直接散落修改 `status`，优先用状态转移函数表达 `state + event -> next state`。
- 状态转移函数尽量保持纯函数，方便用单测覆盖合法和非法转移。

## 判断标准

- 状态互斥：适合用 union status，如 `running / tooling / failed / cancelled / done`。
- 多个组件都依赖同一个任务状态：状态上移到共同父级或 run controller。
- 从状态能算出来的 UI 能力：用派生函数，如 `getRunViewState`。
- 异步返回可能晚于用户操作：必须做 stale response 防护。
- 用户可以 cancel/retry：必须定义哪些状态允许操作。
- 状态转移分散在多个 handler：适合抽成 `transitionRun` 或 reducer。
- 状态机是纯函数：适合补最小单测，而不是只靠手动点 UI 验证。

## 3 分钟深挖

在 AI Agent 前端里，复杂点不是单个 Chat 消息，而是一次 run 会同时驱动多个区域。`running` 时 Chat 可能在 streaming，`tooling` 时 Timeline 要高亮工具，`failed/cancelled` 时 UI 要允许 retry，`done` 时 Diff 才能 review。

如果用 `isLoading`、`isDone`、`hasError`、`isCancelled` 这些 boolean 分散维护，很容易出现矛盾组合，比如 loading 和 done 同时为 true。显式 `RunStatus` 可以让状态互斥，也方便面试时画状态机。

stale response 的核心问题是：异步回调拿到的是当时的上下文，但用户可能已经 cancel 或 retry。比如旧 run 的 assistant mock 800ms 后返回，或者旧 run 的 tool 状态 1000ms 后才更新，如果此时 active run 已经换成新 id，就不能把旧消息或旧 tool 状态写进去。

当前 Demo 用 `activeRunRef` 保存最新 run，并把判断集中到 `isRunCurrent(runId)`。这个函数不是只判断“是否 cancelled”，而是只允许当前 run 仍处在 `running / tooling` 时继续回写：

```ts
if (!isRunCurrent(runId)) {
  return
}
```

这里用 ref 是因为异步回调需要读最新状态，而不是闭包里捕获的旧值。ref 的同步放在 `useEffect` 里，不在 render 阶段写 ref，避免违反 React refs 规则。

状态转移本身不放在每个 handler 里硬写，而是放到 `runStateMachine.ts`：

```ts
transitionRun(run, { type: 'failed', at: Date.now() })
```

这样 handler 仍然可以处理 UI 侧副作用，比如 toast、message、tool call mock，但 run 生命周期的规则集中在一个函数里。

当前补了 `runStateMachine.test.ts`，覆盖：

- `submitted -> running`
- `running -> tooling`
- `running -> failed`
- `done -> failed` 不允许，返回原 run
- `cancelled -> retried` 生成新 run id

## 结合当前 Demo 的版本

当前实现：

- `activeRun`
  - 当前 run 的状态源。
- `getRunViewState(activeRun)`
  - 派生 `isActive`、`canCancel`、`canRetry`、`canReviewResult`。
- `transitionRun(run, event)`
  - 集中表达 run 状态转移。
  - 支持 `submitted`、`tooling-started`、`succeeded`、`failed`、`cancelled`、`retried`。
  - 非法转移返回原 run，比如非 active run 不能直接变成 `failed`。
- `runStateMachine.test.ts`
  - 用 Vitest 覆盖核心合法转移和非法转移。
  - 证明状态机规则可以独立于 UI 验证。
- `handleSubmitMessage`
  - 提交后通过 `transitionRun` 把 active run 改成 `running`。
  - 先追加 user message。
  - 重置 Tool Timeline 为当前 run 的 `pending` 状态。
  - 800ms 后模拟 assistant 回复。
- `activeToolCalls`
  - 当前 run 的工具调用状态源。
- `createPendingToolCalls(runId)`
  - 为新 run 初始化工具调用状态，避免复用旧 run 的 tool 状态。
- `startMockToolingFlow(runId)`
  - 模拟 run 推进到 `tooling`。
  - 推动第一个 tool 从 `pending` 到 `running`，再到 `success`。
  - 最后把 run 推进到 `done`。
- `isRunCurrent(runId)`
  - 统一判断当前异步回调是否还属于 active run。
  - 只允许 `running / tooling` 的当前 run 继续回写。
  - assistant mock 和 tooling mock 都复用这层防护。
- `handleCancelRun`
  - `canCancel` 时把 run 改成 `cancelled`。
- `handleFailRun`
  - active run 时把 run 改成 `failed`。
  - 将当前 running 或首个 pending tool 改成 `failed`。
  - 验证失败终态下旧 timeout 不会把 run 改回 `done`。
- `handleRetryRun`
  - `canRetry` 时生成新的 run id，并进入 `running`。
- `activeRunRef`
  - 让延迟回调读取最新 active run。
  - 防止旧 run 回复或旧 tool 状态污染新 run。

当前 mock 流程：

```text
submit -> running
400ms -> tooling + first tool running
800ms -> assistant message
1000ms -> first tool success
1200ms -> done
```

失败分支：

```text
running/tooling -> Fail mock -> failed
failed -> Retry -> new run id -> running
```

## 追问与应对

追问：为什么不用多个 boolean？

回答：多个 boolean 容易出现非法组合，比如同时 loading 和 done。`RunStatus` 是互斥状态，更适合表达一次任务生命周期。UI 能力再从 status 派生。

追问：为什么 retry 要生成新的 run id？

回答：retry 是一次新的任务尝试。生成新 run id 后，旧 run 的异步返回可以通过 run id 校验被丢弃，避免污染新状态。

追问：为什么要用 ref？

回答：异步回调会在未来执行，如果直接读闭包里的 state，可能是旧值。ref 可以让回调读取最新 active run，用来判断这次回调是否还有效。

追问：为什么不能在 render 里写 ref？

回答：ref 不参与渲染，React 推荐在 event handler 或 effect 里读写。render 阶段写 ref 会被 hooks lint 拦截，也可能造成不可预期行为。当前用 `useEffect` 在 `activeRun` 变化后同步 ref。

追问：cancel 后为什么旧 assistant 不该追加？

回答：cancel 表示用户已经放弃当前 run。如果旧 assistant 还追加，会让用户看到已取消任务又继续输出，破坏状态一致性，也会影响 retry 后的新 run。

追问：failed 和 cancelled 有什么区别？

回答：`failed` 是系统或工具执行失败，`cancelled` 是用户主动终止。两者来源不同，但对前端状态一致性的要求类似：都应该停止旧异步回调继续写入，并允许用户 retry 开启新的 run。

追问：为什么 done 后也不允许旧回调继续写？

回答：`done` 是终态，表示这次 run 的结果已经收敛。旧 callback 再写入可能会改变已完成结果，或者把后到的中间状态写到终态之后，所以当前防护只允许 `running / tooling` 回写。

追问：Tool Timeline 为什么也要做 run id 校验？

回答：Tool Timeline 和 Chat 属于同一次 run 的不同视图。旧 run 的 tool 回调如果晚到，会把新 run 的工具状态改掉，所以 tool 状态更新前也要确认 run id 仍然是当前 active run。

追问：为什么要抽 `transitionRun`？

回答：handler 里直接写 `status`，短期能跑，但状态规则会散在 submit、cancel、fail、retry、timeout 回调里。抽成 `transitionRun` 后，handler 负责事件编排和 UI 副作用，状态机函数负责转移规则。这样更容易看出非法转移，也方便后续补单测。

追问：为什么要给 `transitionRun` 写单测？

回答：它是纯函数，输入是当前 run 和事件，输出是下一个 run，很适合用单测覆盖。这里重点测合法转移和非法转移，比如 `done` 后不能再变成 `failed`。这比只靠页面点击更稳定，也方便后续新增状态时防回归。

## 常见坑

- 用多个 boolean 拼状态，产生矛盾组合。
- cancel 只改按钮文案，没有阻止旧异步回调。
- retry 复用旧 run id，旧响应和新响应混在一起。
- 异步回调里直接信任闭包 state。
- assistant 消息做了 stale 防护，但 tool 状态更新没有做。
- tool state 和 run state 分开更新，却没有统一 run id 校验。
- failed 后没有阻止旧 timeout，导致状态又被改成 done。
- 状态转移散在多个 handler，后续新增状态时容易漏改。
- 抽了状态机函数但不测非法转移，等于只做了代码组织，没有验证规则。
- 在 render 阶段写 ref。
- 只处理 Chat 状态，忘了 Timeline / Diff / Preview 也依赖同一次 run。

## 不该怎么答

- 不要说“旧请求返回就覆盖也没关系”。
- 不要说“cancel 只是隐藏 loading”。
- 不要把当前 mock 延迟回复说成真实 SSE。
- 不要说 ref 是用来触发渲染的；ref 的更新不会触发 render。
