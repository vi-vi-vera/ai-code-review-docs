# 第 8 周知识点：测试与性能复盘

## 1. 本周目标

第 8 周解决的问题是：AI 前端复杂交互如何测试，长消息、长日志、长 diff 如何定位和优化性能问题。

本周不做：

- 不做大而全 E2E。
- 不做完整测试平台。
- 不做复杂监控系统。
- 不做真实线上性能指标伪造。

本周要掌握：

- mock stream / SSE / async state 怎么测。
- 状态机为什么适合单测。
- stale response、cancel、retry、failed 怎么测。
- 长消息、长日志、长 diff 为什么会卡。
- React Profiler / Performance 面板如何定位问题。
- 性能复盘如何记录指标、定位过程、改动和结果。

## 2. AI 前端最该测什么

AI 前端测试重点不是“按钮能不能点”，而是复杂异步状态有没有被正确收口。

优先测：

- 状态机转移是否合法。
- cancel 后旧响应是否还会写 UI。
- retry 后旧 run 的消息是否会污染新 run。
- stream error 是否进入失败态。
- stop generating 和 stream error 是否语义区分。
- postMessage 是否校验 origin / source / type / payload / previewId。
- parser 遇到 invalid JSON / invalid shape 是否降级或报错。

不优先测：

- 所有样式细节。
- 每个静态文案。
- 大而全真实浏览器流程。
- 真实模型输出内容。

## 3. 测试分层

### 单测

适合测试：

- 纯函数状态机。
- parser。
- validator。
- 派生状态函数。
- 工具函数。

例子：

- `transitionRun(run, event)`
- `parseNdjsonChunk(previousBuffer, chunk)`
- `validatePreviewMessage(event, context)`
- `getRunViewState(run)`

特点：

- 快。
- 稳定。
- 好定位。
- 适合覆盖边界条件。

### 组件测试

适合测试：

- 用户点击后 UI 状态变化。
- loading / error / retry / cancel 可见性。
- 表单提交。
- modal 确认流程。

组件测试关注用户能看到什么、能点什么，不关注内部实现细节。

### E2E

适合测试：

- 关键主路径。
- 跨页面或跨模块流程。
- 真实浏览器行为。

第 8 周只保留口述边界，不做完整 E2E。因为当前 Demo 更需要关键单测和性能复盘，而不是把时间花在完整测试金字塔上。

## 4. mock stream / SSE 怎么测

流式输出测试重点：

- chunk 是否追加到同一条 assistant message。
- done 后 message 是否从 `streaming` 变成 `done`。
- stop 后后续 chunk 是否被丢弃。
- error 后 run/message/tool 是否进入失败态。
- retry 后旧 run 的 chunk 是否无法写入新 run。

测试方式：

- 用 mock adapter 控制 chunk 顺序。
- 用 fake timer 控制延迟回调。
- 用 runId / attemptId 模拟旧响应。
- 断言 UI state 或纯函数结果。

一句话：

> stream 测试的核心是事件顺序和状态收口，不是测试模型生成了什么内容。

## 5. 状态机为什么适合单测

状态机适合单测，因为它天然是：

```text
current state + event -> next state
```

例如：

- `running + cancelled -> cancelled`
- `running + failed -> failed`
- `done + failed -> done`
- `cancelled + retried -> running(new run id)`

单测要覆盖：

- 合法转移。
- 非法转移。
- 终态不能被旧事件改写。
- retry 是否生成新 run。
- timestamp / runId 是否正确更新。

这样能避免只靠手动点击验证复杂状态。

## 6. 长消息 / 长日志 / 长 diff 为什么会卡

常见原因：

- DOM 节点太多。
- 每个 chunk 都触发整页 re-render。
- 长文本频繁拼接和布局。
- 自动滚动频繁触发布局计算。
- diff 全量展开，代码块太长。
- Timeline / log 每次新增都重新渲染全部项。

典型表现：

- 输入框卡顿。
- 滚动掉帧。
- chunk 输出时页面抖动。
- DevTools Performance 里 scripting / rendering 时间很高。
- React Profiler 里无关组件反复 re-render。

## 7. 优化方向

### 状态切片

不要让一个巨大 state 更新导致整页重渲染。

可以拆分：

- messages。
- tool calls。
- file changes。
- preview state。
- transient UI state。

### 渲染收敛

对于高频 chunk：

- 合并多次小更新。
- requestAnimationFrame 批量刷新。
- 不让每个 token 都引发全局状态更新。
- 长文本分段展示。

### 长列表优化

对于长日志、长消息、长 diff：

- 虚拟列表。
- 折叠默认不重要内容。
- 只渲染当前选中文件 diff。
- 大文件截断并提供展开。
- 日志按等级或步骤过滤。

### React 优化

常见手段：

- `memo`。
- 稳定 callback。
- selector。
- 状态下沉或上移到合理位置。
- 避免把频繁变化状态放在过高层级。

注意：不要为了优化而盲目 `memo`。先定位，再优化。

## 8. React Profiler 怎么看

React Profiler 主要看：

- 哪些组件 re-render。
- 每次 commit 花多久。
- re-render 原因是否合理。
- 是否有无关组件被频繁带着更新。

定位顺序：

1. 录制一个具体操作，例如 stream 输出或切换文件。
2. 找 commit 时间较长的点。
3. 看哪些组件重复渲染。
4. 判断是 props 变化、state 变化还是父组件更新导致。
5. 做最小优化。
6. 再录一次对比。

## 9. Performance 面板怎么看

Performance 面板主要看：

- scripting 时间。
- rendering / painting 时间。
- layout 是否频繁。
- long task。
- scroll 是否掉帧。

用于排查：

- 长 diff 渲染卡。
- 自动滚动抖动。
- 大量日志追加卡。
- 输入框响应慢。

## 10. 性能复盘怎么写

一篇有效的性能复盘至少包含：

- 背景：哪个场景卡。
- 指标：卡在哪里，用什么观察到。
- 定位：Profiler / Performance 看到什么。
- 原因：是哪类渲染或状态问题。
- 改动：做了什么最小优化。
- 结果：优化前后有什么变化。
- 风险：当前没解决什么。

不要只写：

> 优化了性能，页面更流畅。

要写成：

> 在长消息追加场景下，Profiler 发现每个 chunk 会带动 DiffPreview 和 ToolTimeline 重渲染。改动后把 streaming message 更新收敛到 Chat 区域，并减少无关 props 变化。优化后同一场景 commit 数量减少，长任务减少。当前仍未接入虚拟列表。

## 11. 上线前如何防回归

最小防线：

- 状态机单测。
- parser / validator 单测。
- cancel / retry / failed 关键路径测试。
- golden cases。
- lint / typecheck / build。
- 性能复盘记录高风险场景。

如果要更完整：

- 组件测试覆盖核心交互。
- E2E 覆盖主流程。
- CI 里跑测试和构建。
- 性能预算和 bundle 分析。

## 12. 面试回答模板

如果被问“AI 前端复杂交互如何测试和优化”，可以这样答：

我会先把测试重点放在状态和边界上，而不是测模型内容。状态机、parser、postMessage validator 这类纯函数适合单测；streaming、cancel、retry、failed 这类复杂交互要用 mock stream 或 fake timer 控制事件顺序，验证旧响应不会写入当前 run。

性能上，我会优先看长消息、长日志、长 diff 这些高风险场景。定位时先用 React Profiler 看哪些组件频繁 re-render，再用 Performance 面板看 scripting、rendering、layout 和 long task。优化不会一上来就乱加 memo，而是根据定位结果做状态切片、渲染收敛、折叠或虚拟列表。

复盘里我会记录场景、指标、定位过程、改动和结果。这样面试时不只是说“我做过性能优化”，而是能说明我怎么发现问题、怎么验证优化有效。

## 13. 自测题

1. AI Chat 流式输出最应该测哪些场景？
2. 为什么状态机适合单测？
3. stop generating 和 stream error 测试重点有什么区别？
4. stale response 测试应该如何构造？
5. 长消息 / 长日志为什么会卡？
6. React Profiler 和 Performance 面板分别看什么？
7. 性能复盘至少应该包含哪些部分？
8. 为什么不要一上来就加 `memo`？
