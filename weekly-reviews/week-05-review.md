# 第 5 周复盘：Prompt、Tool Calling 与结构化输出

## 本周结论

第 5 周不是失败周。

本周有明确 Demo 增量：结构化 review findings 展示、golden cases 回归基线展示、最小 NDJSON parser 与单测。

这一周的核心收获是：LLM 输出不能只靠自然语言消费，前端需要 prompt 约束、schema 契约、解析边界和 golden cases 才能把结果稳定落到 UI。

## 本周 Demo 增量

- 定义 `ReviewFinding`、`ReviewSeverity`、`ReviewCategory`、`StructuredReviewOutput`。
- Diff Preview 展示结构化 review findings。
- 每条 finding 展示 `severity / category / explanation / suggestion`。
- 新增 `goldenCases.ts`，从 5 条扩到 10 条。
- Diff Preview 展示 Golden cases 区块，说明它们是 prompt/schema 回归基线。
- 新增 `structuredStreamParser.ts`，实现最小 `parseNdjsonChunk(previousBuffer, chunk)`。
- 新增 `structuredStreamParser.test.ts`，覆盖跨 chunk 拼接、完整 event、invalid JSON、invalid event shape。

## 本周面试证据

- `A-todos/knowledge-points/05-prompt-tool-calling-structured-output.md`
- `A-todos/interview-cards/15-structured-output-tool-calling-golden-cases.md`
- `A-todos/demo-design-notes/02-structured-stream-parsing.md`
- `A-todos/ai-code-review-workbench/src/types.ts`
- `A-todos/ai-code-review-workbench/src/mockData.ts`
- `A-todos/ai-code-review-workbench/src/goldenCases.ts`
- `A-todos/ai-code-review-workbench/src/structuredStreamParser.ts`
- `A-todos/ai-code-review-workbench/src/structuredStreamParser.test.ts`
- `A-todos/ai-code-review-workbench/src/components/DiffPreview.tsx`

## 是否跑偏

没有。

- 没有做模型训练或微调。
- 没有搭完整 RAG 平台。
- 没有搭完整 eval 平台。
- 没有接真实模型。
- golden cases 没强行扩到 20 条，先保可演示和可解释闭环。

## 第 5 周验收

- review schema：通过。
- structured findings 展示：通过。
- partial JSON / NDJSON 解析设计：通过。
- 最小 NDJSON parser：通过。
- golden cases 初版：通过，当前 10 条。
- 结构化输出面试卡：通过。

## 仍有缺口

- 当前仍是 mock structured output，不是真实模型输出。
- `parseNdjsonChunk` 只是最小 parser，没有接入真实 stream runner。
- 还没有运行时 schema 库校验。
- golden cases 未扩到 20 条完整集。
- RAG / eval 只保留基础口述边界，没有搭系统。

## 第 6 周第一件事

进入第 6 周：LLM 输出安全与确认机制。

按新规则，先生成纯知识文档：

`A-todos/knowledge-points/06-llm-output-safety-and-confirmation.md`

第 6 周第一步要先理解：

- LLM 输出为什么是不可信输入。
- Markdown / HTML sanitize。
- prompt injection。
- 越权 tool calling。
- 敏感操作确认。
- postMessage origin 校验。

验收优先级：

- 先补纯知识文档。
- 再做 Demo 中的恶意 Markdown case / sanitize mock。
- 最后沉淀 LLM 输出安全面试卡。
