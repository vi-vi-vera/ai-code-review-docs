# Chat Message 渲染性能复盘

## 背景

AI Chat 流式输出会持续追加 assistant message 内容。长消息场景下，如果消息列表、输入框、安全面板和父级状态耦合过紧，容易出现输入或 streaming 时无关区域跟着重渲染。

本次复盘只做第 8 周最小优化，不做完整虚拟列表，不伪造线上指标。

## 观察

当前 `ChatPanel` 同时管理：

- draft 输入框状态。
- message list 渲染。
- streaming 状态按钮。
- LLM safety panel。

风险是：用户输入 draft 或 streaming chunk 更新时，消息列表和消息项容易跟着同一组件重新执行渲染逻辑。

## 改动

新增：

- `components/MessageList.tsx`

拆分：

- `MessageList`
  - 接收 `messages`。
  - 使用 `memo`。
- `MessageItem`
  - 接收单条 `message`。
  - 使用 `memo`。

更新：

- `ChatPanel` 不再内联 map messages。
- `ChatPanel` 只负责 draft、submit、按钮和组合子组件。

## 为什么这样做

这次优化的目标不是让 streaming chunk 完全不渲染消息列表。streaming message 本身变化时，相关 message item 必须更新。

这次优化主要降低两类无关渲染风险：

- draft 输入变化时，不需要重新执行整段 message list map。
- messages 数组中未变化的 message 对象，可以通过 memoized `MessageItem` 避免重复渲染。

## 验证

已运行：

- `npm run test`
- `npm run build`
- `npm run lint`

结果：

- 5 个测试文件通过。
- 19 条测试用例通过。
- 构建通过。
- lint 通过。

## 当前没有做

- 没有接 React Profiler 真实截图。
- 没有做虚拟列表。
- 没有做 requestAnimationFrame 批量 chunk 更新。
- 没有改 streaming message 的状态写入方式。
- 没有做长 diff 渲染优化。

## 后续可选优化

如果后续长消息仍然卡，可以继续：

- 用 React Profiler 录制 streaming 场景。
- 把 streaming content 更新收敛到更小状态范围。
- 合并多个 chunk 后再更新 UI。
- 对长日志或长消息做虚拟列表。
- 对长 diff 默认折叠，只渲染 selected file。

## 面试口述

> 我不会一上来就盲目加 memo。第 8 周这个优化是先观察到 ChatPanel 同时包含 draft 和 message list，输入变化可能带着消息列表一起重渲染，所以先把 MessageList 和 MessageItem 拆出来并 memo 化。这个改动不能解决所有长消息性能问题，但能降低无关重渲染风险。后续如果要继续优化，我会用 React Profiler 录制 streaming 场景，再决定是否做状态切片、chunk 合并或虚拟列表。
