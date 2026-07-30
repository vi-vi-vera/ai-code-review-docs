# 第 5 周知识点：Prompt、Tool Calling 与结构化输出

## 1. 本周目标

第 5 周解决的问题是：如何让 LLM 的输出从“自然语言一大段”变成前端可解析、可展示、可验证的结构化结果。

本周不做：

- 不做模型训练。
- 不做微调。
- 不做完整 RAG 平台。
- 不做完整 eval 平台。
- 不接真实模型也可以先学清楚边界。

本周要掌握：

- prompt 如何约束输入和输出。
- tool calling 为什么需要 schema。
- structured output 怎么建模。
- partial JSON / streaming chunk 为什么难解析。
- golden cases 如何验证 prompt / schema 变更有没有退化。

## 2. Prompt 约束

### 核心概念

Prompt 不是“把需求告诉模型”这么简单。产品化的 prompt 需要明确：

- 角色：模型应该扮演什么角色。
- 任务：这次要完成什么。
- 输入：模型会收到哪些信息。
- 约束：哪些不能做，哪些必须做。
- 输出格式：希望模型返回什么结构。
- 失败兜底：信息不足时怎么回答。

### 好 prompt 的标准

- 输入边界清楚。
- 输出格式清楚。
- 禁止事项清楚。
- 信息不足时允许拒答或要求补充。
- 不把内部敏感信息暴露给模型。

### 面试说法

我会把 prompt 当成 AI 功能的接口设计，而不是文案。它需要定义输入、任务、输出格式和失败兜底。尤其是前端要消费模型结果时，prompt 不能只要求“请给建议”，而要明确返回字段、枚举值和错误时的 fallback。

### 常见误区

- prompt 只写一句自然语言。
- 只要求“返回 JSON”，但没有字段定义。
- 没有说明信息不足时怎么处理。
- 把敏感上下文直接塞给模型。
- 每次改 prompt 都不做回归验证。

## 3. Structured Output

### 核心概念

Structured output 是让模型按固定结构返回结果，方便程序解析和展示。

例如一次代码 review 可以结构化成：

```ts
type ReviewFinding = {
  id: string
  filePath: string
  severity: 'low' | 'medium' | 'high'
  category: 'bug' | 'security' | 'performance' | 'maintainability'
  title: string
  explanation: string
  suggestion: string
}
```

### 为什么重要

自然语言适合阅读，但不适合程序稳定消费。

结构化输出可以让前端：

- 渲染文件级建议。
- 做 severity 筛选。
- 绑定到 diff 行。
- 展示可操作按钮。
- 做 golden cases 校验。

### 判断标准

- 需要 UI 分区展示：适合结构化。
- 需要筛选、排序、统计：适合结构化。
- 需要后续 tool 继续处理：适合结构化。
- 只是解释性回答：可以保留自然语言。

### 常见误区

- 所有内容都强行结构化，导致表达僵硬。
- schema 字段太随意，前端无法稳定渲染。
- 字段全 optional，等于没有约束。
- 没有版本号，后续 schema 变更难兼容。

## 4. Tool Calling

### 核心概念

Tool calling 是让模型在需要时调用外部工具，而不是只靠自身生成答案。

一个 tool 通常需要定义：

- name：工具名。
- description：什么时候用这个工具。
- input schema：参数结构。
- output schema：返回结构。
- error shape：失败时怎么表达。
- permission：是否需要用户确认或权限校验。

### 解决什么问题

模型本身不应该凭空知道外部状态。Tool calling 让模型可以通过受控工具获取信息或执行动作。

常见工具：

- 读取文件。
- 解析 diff。
- 搜索代码。
- 运行测试。
- 生成 patch。
- 启动预览。

### 前端关心什么

前端不一定直接执行工具，但要展示工具过程：

- 工具名。
- 参数摘要。
- 当前状态。
- 输出摘要。
- 错误原因。
- 是否需要用户确认。

### 面试说法

Tool calling 的核心不是“模型能调用函数”，而是把外部能力变成受控接口。每个 tool 都应该有 schema、参数校验、错误结构和权限边界。前端要能展示工具状态，并对高风险工具提供确认或拒绝入口。

### 常见误区

- tool 参数没有 schema。
- 模型说要执行就直接执行。
- 工具失败只返回字符串 error。
- 没有区分只读工具和写操作工具。
- 高风险工具没有用户确认。

## 5. Schema 设计

### 核心概念

Schema 是结构化输出和 tool calling 的契约。

好的 schema 应该：

- 字段少而明确。
- 枚举值稳定。
- required 字段清楚。
- 错误结构明确。
- 支持版本演进。

### 示例

```ts
type ReviewOutput = {
  schemaVersion: '1'
  summary: string
  findings: ReviewFinding[]
  suggestedActions: Array<{
    id: string
    label: string
    type: 'apply_patch' | 'request_changes' | 'ignore'
  }>
}
```

### 判断标准

- UI 必须展示的字段：required。
- 可能为空但语义明确：允许空数组，不要随意 optional。
- 有固定范围：用 union / enum。
- 外部输入：运行时校验后再进入内部类型。
- 未来会变：加 schemaVersion。

### 常见误区

- schema 按模型输出习惯设计，不按产品 UI 设计。
- severity、category 等字段用自由文本。
- 一个字段承载多个语义。
- 错误和成功结果混在同一个松散对象里。

## 6. Partial JSON 与流式解析

### 核心概念

流式输出里，chunk 可能只是 JSON 的一部分。

例如：

```text
{"findings":[{"filePath":"src/App
```

这不是合法 JSON，不能直接 `JSON.parse`。

### 难点

- chunk 边界不等于 JSON 边界。
- 字符串可能被切开。
- 数组元素可能分多次返回。
- Markdown 和 JSON 混在一起会更难解析。
- 失败中断时可能只拿到半个结构。

### 常见策略

- 最简单：等完整响应结束后再 parse。
- 中等复杂：按行协议输出 NDJSON，每行一个完整 JSON event。
- 更复杂：使用事件流协议，每个 event 都是完整结构。
- 最复杂：做真正的增量 JSON parser。

### 面试说法

流式结构化解析的关键是不要把 chunk 当成完整 JSON。更稳的方式是让服务端或模型输出一条条完整事件，例如 `finding_added`、`summary_delta`，前端按 event 解析和更新 UI。如果只是普通 JSON，最好等完整后再 parse，或者使用 NDJSON 这类更适合流式的格式。

### 常见误区

- 每个 chunk 都直接 `JSON.parse`。
- 既要求流式展示，又要求模型一次返回完整 JSON。
- 没有处理半包、断流和 parse error。
- parse 失败后 UI 没有降级方案。

## 7. Golden Cases

### 核心概念

Golden cases 是一组固定测试样例，用来验证 prompt、schema、tool calling 改动有没有让输出退化。

每条 case 至少包含：

- 输入。
- 期望输出结构。
- 关键断言。
- 不允许出现的结果。
- 失败时的归因备注。

### 为什么需要

AI 输出不稳定，不能只靠“看起来还行”判断质量。Prompt 或 schema 一改，可能：

- 丢字段。
- severity 判断变差。
- 输出格式变坏。
- 找不到关键问题。
- 产生更多幻觉。

### 最小格式

```ts
type GoldenCase = {
  id: string
  title: string
  input: string
  expected: {
    minFindings: number
    requiredCategories: string[]
    mustMention: string[]
    mustNotMention: string[]
  }
}
```

### 判断标准

- case 要覆盖正常、边界、失败和安全场景。
- 不必一开始自动评分，人工 checklist 也可以。
- 每次改 prompt / schema 后要跑一遍。
- bad case 要记录原因：prompt 问题、schema 问题、上下文问题、模型问题、tool 问题。

### 常见误区

- 只写 happy path。
- case 太泛，无法判断好坏。
- 只看自然语言质量，不看结构字段。
- prompt 改了但不回归。

## 8. RAG / Eval 只做口述边界

### RAG 口述链路

第 5 周只需要能讲清基础链路：

```text
document -> chunk -> embedding -> retrieval -> rerank -> answer with citations
```

不需要搭完整 RAG。

### Eval 口述链路

第 5 周只需要能讲清：

```text
golden cases -> run prompt/tool changes -> compare outputs -> record regressions
```

不需要搭完整评估平台。

### 跑偏提醒

这会偏离本周目标。它不能直接转化为 Demo 增量或面试证据。建议压缩成：20 条 golden cases + 结构化输出设计说明 + 口述 RAG/eval 基础链路。

## 9. 面试常见问法

- 如何让 LLM 输出稳定被前端消费？
- 结构化输出和普通自然语言回答有什么区别？
- Tool calling 的 schema 应该怎么设计？
- 流式返回 partial JSON 怎么处理？
- golden cases 是什么，怎么用？
- prompt 改动后怎么防止质量退化？
- RAG / eval 你能讲清基础链路吗？

## 10. 60 秒回答模板

我会把 LLM 输出当成一个不稳定的外部输入，所以不会让前端直接依赖自由文本。第一层是 prompt 约束，明确任务、输入边界、输出格式和失败兜底；第二层是 schema，定义前端真正需要的字段、枚举和 required；第三层是运行时解析和校验，校验通过后再进入 UI 状态。

如果是流式输出，我不会每个 chunk 都直接 parse 成 JSON，因为 chunk 可能只是半个结构。更稳的方式是让流里每个 event 都是完整结构，或者使用 NDJSON；如果只是完整 JSON，就等结束后再 parse。

为了避免 prompt 或 schema 改动后退化，我会准备 golden cases，覆盖正常、边界、失败和安全场景。每次改 prompt、tool schema 或结构化输出格式，都用这些 case 检查字段完整性、关键问题是否命中、是否出现幻觉或格式错误。

## 11. 自测题

1. Prompt 和普通需求描述有什么区别？
2. 为什么结构化输出比自然语言更适合前端消费？
3. Tool calling 的 schema 至少要定义哪些内容？
4. 为什么不能每个 stream chunk 都 `JSON.parse`？
5. NDJSON 和完整 JSON 在流式解析上有什么区别？
6. Golden cases 解决什么问题？
7. 一条好的 golden case 应该包含哪些字段？
8. prompt 改动后发现输出退化，你会从哪些层排查？
9. RAG 基础链路是什么？
10. 第 5 周为什么不搭完整 eval 平台？
