# 第 8 周复盘：测试与性能复盘

## 本周结论

第 8 周不是失败周。

本周有明确 Demo 增量：新增 stream adapter 关键测试，并把 Chat message list 从 `ChatPanel` 中拆出为 memoized `MessageList / MessageItem`，完成一次小型长消息渲染性能复盘。

这一周的核心收获是：AI 前端测试优先测状态边界和异步收口，不测模型具体输出；性能优化要先定位和记录边界，不要把最小结构优化夸成完整性能方案。

## 本周 Demo 增量

- 新增 `streamAdapter.test.ts`。
- 覆盖 `startMockTextStream`：
  - chunks 按顺序触发 `onChunk`。
  - final chunk 后触发 `onDone`。
  - `abort()` 后 pending chunks 不再触发。
  - `abort()` 后不触发 `onDone`。
- 测试数增加到 5 个测试文件 / 19 条用例。
- 新增 `MessageList.tsx`。
- 从 `ChatPanel` 中拆出 message list 渲染。
- `MessageList` / `MessageItem` 使用 `memo`。
- 降低 draft 输入变化导致消息列表重复渲染的风险。

## 本周面试证据

- `A-todos/knowledge-points/08-testing-performance-review.md`
- `A-todos/interview-cards/18-testing-stream-and-performance.md`
- `A-todos/demo-design-notes/04-chat-message-render-performance.md`
- `A-todos/learning-progress.md` 第 8 周记录
- `A-todos/ai-code-review-workbench/src/streamAdapter.test.ts`
- `A-todos/ai-code-review-workbench/src/components/MessageList.tsx`
- `A-todos/ai-code-review-workbench/src/components/ChatPanel.tsx`
- 既有测试证据：
  - `runStateMachine.test.ts`
  - `structuredStreamParser.test.ts`
  - `previewMessage.test.ts`
  - `llmSafety.test.ts`

## 是否跑偏

没有。

- 没有做大而全 E2E。
- 没有搭完整测试平台。
- 没有搭完整性能监控平台。
- 没有伪造线上性能指标。
- 没有把 memo 小优化说成完整长列表方案。

## 第 8 周验收

- 纯知识文档：通过。
- 测试与性能前置知识验收：通过。
- 2-3 个关键测试：通过，当前新增 2 条 stream adapter 测试。
- 测试用例通过：通过，5 个测试文件 / 19 条用例。
- 小型性能优化：通过，抽出 memoized `MessageList / MessageItem`。
- 性能复盘：通过，已记录背景、观察、改动、验证、未做事项。
- 测试 / 性能面试卡：通过。

## 仍有缺口

- 没有 React Profiler 真实截图。
- 没有 Performance 面板录制结果。
- 没有虚拟列表。
- 没有 requestAnimationFrame 批量 chunk 更新。
- 没有完整组件测试或 E2E。
- 长 diff 性能还没有专项处理。

## 第 9 周第一件事

进入第 9 周：最小 SSE 后端 + 后端建模。

按规则，先生成纯知识文档：

`A-todos/knowledge-points/09-minimal-sse-backend-and-modeling.md`

第 9 周第一步要先理解：

- AI 应用后端实体模型：
  - user
  - project
  - run
  - message
  - tool_call
  - file_change
- 最小 SSE handler。
- run id / request id。
- 超时、取消和错误事件。
- 错误码设计。
- 日志字段。

边界提醒：

> 这里要撑住的是 AI 应用全栈偏前端追问，不是转后端。保留实体模型、SSE handler、run 状态机、错误码、日志字段即可，不扩成完整 CRUD、数据库迁移、队列平台或权限平台。

验收优先级：

- 先补第 9 周纯知识文档。
- 再做最小 SSE 后端。
- 再补后端实体模型 / 错误码 / 日志字段设计。
- 最后沉淀最小后端面试卡。
