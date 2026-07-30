# Testing Stream / Performance Review

## 可能问法

- AI Chat 流式输出怎么测？
- stop generating / abort 怎么验证？
- 状态机为什么适合单测？
- 复杂 AI 前端上线前如何防回归？
- 长消息、长日志、长 diff 卡顿怎么定位？
- 性能复盘应该怎么写？

## 60 秒回答骨架

AI 前端测试我会优先测状态和边界，而不是测模型具体生成了什么。像状态机、parser、postMessage validator、stream adapter 这类逻辑，都适合拆成纯函数或独立模块做单测，因为它们本质上是输入事件到输出状态的映射。

流式输出最关键的是事件顺序和状态收口。比如 chunks 要追加到同一条 assistant message，done 后从 `streaming` 变成 `done`，stop/abort 后后续 chunk 不能再写 UI，error 后 run/message/tool 要进入失败态，retry 后旧 run 的 chunk 不能污染新 run。

性能上，我会优先看长消息、长日志、长 diff 这种高风险场景。定位时先用 React Profiler 看哪些组件频繁 re-render，再用 Performance 面板看 scripting、rendering、layout 和 long task。复盘里要记录背景、指标、定位、原因、改动、结果和风险。

## 60 秒口述版

AI Chat 的测试重点不是验证模型回答内容，而是验证复杂异步状态有没有被正确收口。我会优先测 stream、状态机、parser、validator 这些边界逻辑，因为它们决定 cancel、retry、failed、stale response 这些高风险场景是否稳定。

比如流式输出里，我会测 chunks 是否按顺序追加，最后是否触发 done；用户 abort 后，后续 chunk 和 done 都不能再触发。状态机这类逻辑适合单测，因为它天然是 `current state + event -> next state`，可以覆盖合法转移、非法转移和终态保护。

性能上，我会重点看长消息、长日志、长 diff。卡顿通常来自 DOM 节点多、每个 chunk 都触发大范围 re-render、长文本频繁布局或自动滚动触发布局计算。定位时先用 Profiler 和 Performance 找证据，再做状态切片、渲染收敛、折叠或虚拟列表，最后写复盘说明优化前后变化和仍有风险。

## 综合口述答案

如果让我设计 AI 前端的测试和性能保障，我会先把重点放在状态边界，而不是测试模型具体说了什么。像状态机、stream adapter、parser、postMessage validator 这些逻辑，本质上都是输入事件到输出状态的映射，适合做单测。

以流式 Chat 为例，我会测 chunk 是否按顺序触发、是否追加到同一条 assistant message、最后是否触发 done；更重要的是测 stop 或 abort 以后，后续 chunk 和 done 都不能再触发。因为 AI 产品里最容易出问题的不是 happy path，而是 cancel、retry、failed、stale response 这些异步边界。

性能上，我会优先关注长消息、长日志和长 diff。它们常见卡顿原因是 DOM 节点太多、每个 chunk 都触发大范围 re-render、长文本频繁布局、自动滚动触发布局计算。定位时我会先用 React Profiler 看哪些组件反复 re-render，再用 Performance 面板看 scripting、rendering、layout 和 long task。

当前 Demo 里我做了一个最小优化：把 `ChatPanel` 里的 message list 抽成 memoized `MessageList` 和 `MessageItem`，避免 draft 输入变化时重新执行整段 message list 渲染。这个优化不是完整长列表方案，也没有替代 Profiler 实测，但它能说明我会先识别状态耦合，再做小步优化，并在复盘里写清楚当前解决了什么、没解决什么。

## 当前 Demo 版本

当前 Demo 已有测试证据：

- `runStateMachine.test.ts`
  - 覆盖 run 状态合法 / 非法转移。
  - 验证终态不能被旧事件随意改写。
- `structuredStreamParser.test.ts`
  - 覆盖跨 chunk 拼接。
  - 覆盖 invalid JSON / invalid shape。
- `previewMessage.test.ts`
  - 覆盖 invalid origin / source / shape / stale preview id。
- `llmSafety.test.ts`
  - 覆盖危险 HTML、事件属性、危险链接 sanitize。
- `streamAdapter.test.ts`
  - 覆盖 mock chunks 顺序触发。
  - 覆盖 final chunk 后触发 `onDone`。
  - 覆盖 `abort()` 后 pending chunks 不再触发。
  - 覆盖 `abort()` 后不触发 `onDone`。
- `MessageList.tsx`
  - 将 message list 从 `ChatPanel` 中拆出。
  - 使用 memoized `MessageList` / `MessageItem` 降低无关重渲染风险。
- `04-chat-message-render-performance.md`
  - 记录长消息渲染风险、最小优化、验证方式和未解决问题。

当前测试数量：5 个测试文件，19 条用例。

## 测试原则

- 优先测状态边界，不测模型内容。
- 优先测纯函数和 adapter，不一开始就做大 E2E。
- async / stream 测试要控制事件顺序。
- cancel / retry / failed 要测旧响应是否被丢弃。
- parser / validator 要测非法输入。
- 测试命名要体现风险，而不是只写 happy path。

## 性能定位原则

- 先定位，再优化。
- 不盲目加 `memo`。
- 长消息关注高频更新和滚动。
- 长日志关注 DOM 数量和过滤策略。
- 长 diff 关注是否全量展开。
- React Profiler 看组件 re-render 和 commit。
- Performance 面板看 scripting、rendering、layout、long task。

## 性能复盘模板

一篇性能复盘至少包含：

- 背景：哪个场景卡。
- 指标：卡在哪里，用什么观察到。
- 定位：Profiler / Performance 看到什么。
- 原因：是哪类渲染或状态问题。
- 改动：做了什么最小优化。
- 结果：优化前后有什么变化。
- 风险：当前没解决什么。

## 追问与应对

追问：为什么不优先测真实模型输出？

回答：真实模型输出不稳定，不适合作为前端单测的核心断言。前端更应该测自己的状态边界，比如 parser、stream adapter、状态机、stale response 防护。模型质量可以用 golden cases 或人工评估补充。

追问：为什么 stream adapter 要单测？

回答：因为 UI 是否稳定，很依赖 adapter 是否按预期触发 `onChunk / onDone / abort`。如果 abort 后旧 chunk 还能触发，UI 层再怎么写也容易被旧响应污染。

追问：什么时候需要组件测试或 E2E？

回答：组件测试适合验证用户交互后 UI 是否变化，比如点击 stop 后按钮和状态是否收口；E2E 适合覆盖主路径。但第 8 周当前阶段先保关键单测，避免把时间花在大而全 E2E。

追问：长消息卡顿怎么优化？

回答：先定位是 re-render、layout 还是 DOM 数量问题。常见优化是状态切片、合并 chunk 更新、只渲染可见内容、长内容折叠或虚拟化。优化后要用相同场景再测一次。

## 不该怎么答

- 不要说“我点过页面，所以测试过了”。
- 不要只测 happy path。
- 不要把模型输出内容当稳定单测断言。
- 不要一上来做完整 E2E，忽略状态机和 parser 单测。
- 不要性能问题没定位就乱加 `memo`。
- 不要写“优化后更流畅”但没有定位过程和结果。

## 自测题

1. AI Chat 流式输出最应该测哪些场景？
2. `abort()` 后为什么不应该触发 `onDone`？
3. 状态机为什么适合单测？
4. parser / validator 为什么要测非法输入？
5. 长消息、长日志、长 diff 为什么会卡？
6. React Profiler 和 Performance 面板分别看什么？
7. 性能复盘至少包含哪些部分？

## 本卡新增作品集证据

- `A-todos/knowledge-points/08-testing-performance-review.md`
- `A-todos/ai-code-review-workbench/src/streamAdapter.ts`
- `A-todos/ai-code-review-workbench/src/streamAdapter.test.ts`
- `A-todos/ai-code-review-workbench/src/runStateMachine.test.ts`
- `A-todos/ai-code-review-workbench/src/structuredStreamParser.test.ts`
- `A-todos/ai-code-review-workbench/src/previewMessage.test.ts`
- `A-todos/ai-code-review-workbench/src/llmSafety.test.ts`
- `A-todos/ai-code-review-workbench/src/components/MessageList.tsx`
- `A-todos/demo-design-notes/04-chat-message-render-performance.md`
