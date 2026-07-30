# 第 3 周复盘：SSE 与流式 Chat

## 本周结论

第 3 周不是失败周。

本周有明确 Demo 增量：mock assistant chunks、Stop generating、stream error、stream adapter、fetch stream adapter 草稿。

## 本周 Demo 增量

- Chat 提交后创建 `streaming` assistant message。
- chunks 逐步 append 到同一条 assistant message。
- 完成后 assistant message 进入 `done`。
- Stop generating 后 run 进入 `cancelled`，pending/running tool 进入 `skipped`，后续 chunks 不再写入。
- Fail stream 后 run 进入 `failed`，assistant message 进入 `error`，pending/running tool 进入 `failed`。
- `streamAdapter.ts` 抽出 `onChunk / onDone / onError / abort` 边界。
- `startFetchTextStream` 展示 fetch stream 未来接入边界，但没有接真实后端。

## 本周面试证据

- `A-todos/interview-cards/11-sse-streaming-chat-abort.md`
- `A-todos/interview-cards/13-jd-screening-template.md`
- `A-todos/ai-code-review-workbench/src/streamAdapter.ts`
- `A-todos/ai-code-review-workbench/src/App.tsx`
- `A-todos/ai-code-review-workbench/src/components/ChatPanel.tsx`

## 是否跑偏

没有。

- 没有开第二项目。
- 没有接真实后端。
- 没有提前扩展 Nginx buffering。
- fetch stream 只是 adapter 草稿，用来说明未来真实接口接入边界。

## 第 3 周验收

- 流式文本可演示：通过。
- cancel 可中断流：通过。
- SSE / streaming / AbortController 面试卡：通过。
- JD 筛选表初版：通过。

## 仍有缺口

- 尚未接真实 SSE 后端，但这不是第 3 周必须项。
- SSE / fetch stream / AbortController 需要后续做口述验收，避免只会看文档。
- Nginx buffering 暂不展开，等真实部署或第 9-10 周再处理。

## 第 4 周第一件事

进入第 4 周：Tool Timeline 与 AI 产品 UX。

第一步：Tool Timeline 展开/折叠 + 状态文案表。

验收优先级：

- tool item 可展开/折叠。
- 每个 tool 有清晰状态文案。
- `failed` / `skipped` 状态能解释用户下一步。
- 沉淀 Tool Timeline 设计卡。
