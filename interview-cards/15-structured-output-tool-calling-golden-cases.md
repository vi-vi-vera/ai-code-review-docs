# Structured Output / Tool Calling / Golden Cases

## 可能问法

- 如何让 LLM 输出稳定被前端消费？
- 结构化输出和自然语言回答有什么区别？
- Tool calling 的 schema 应该怎么设计？
- 流式返回 partial JSON 怎么处理？
- Golden cases 是什么，怎么用？
- Prompt 或 schema 改了以后，怎么防止质量退化？

## 60 秒回答骨架

我会把 LLM 输出当成不稳定的外部输入，不会让前端直接依赖自由文本。第一层是 prompt 约束，明确角色、任务、输入范围、输出格式和失败兜底；第二层是 schema，定义前端真正需要的字段、枚举和 required；第三层是运行时解析和校验，校验通过后再进入 UI 状态。

如果前端要展示代码 review 结果，我会让模型输出结构化 findings，比如 `filePath / severity / category / title / explanation / suggestion`。这样 UI 可以按文件展示、按 severity 标注，也能把结果绑定到 diff 和 confirm/reject 操作。

为了避免 prompt 或 schema 改动后退化，我会准备 golden cases。每条 case 有输入、期望类别、必须命中的关键词和禁止出现的说法。每次改 prompt、tool schema 或结构化输出格式，都用这些 case 做回归检查。

## 60 秒口述版

我不会让前端直接依赖 LLM 的自由文本，因为自由文本不稳定，字段、顺序和说法都可能变。产品化时我会先用 prompt 明确角色、任务、输入范围和输出格式，再用 schema 定义前端真正要消费的字段，比如 `filePath / severity / category / title / explanation / suggestion`。

前端拿到结构化结果后，还要做运行时解析和校验。TypeScript 只能约束我们自己的代码，不能保证模型真实输出一定符合类型。尤其是流式场景里，chunk 只是传输分片，不是完整 JSON，所以要么等完整响应后 parse，要么用 NDJSON 这种每行完整事件的方式处理。

为了防止 prompt 或 schema 改动带来退化，我会准备 golden cases。每条 case 固定输入、期望类别、必须命中的点和不该出现的说法。这样每次改 prompt、tool schema 或解析逻辑，都能有一组回归样例证明质量没有明显倒退。

## 3 分钟深挖

自然语言回答适合人读，但不适合程序稳定消费。比如模型说“这里可能有状态问题”，前端很难稳定判断这个问题属于哪个文件、严重程度是什么、能不能生成操作按钮。结构化输出把这些信息变成固定字段，前端就可以稳定渲染。

Prompt 的作用不是简单“告诉模型做什么”，而是定义 AI 功能的输入输出契约。一个产品化 prompt 至少要说明角色、任务、输入内容、输出格式、禁止事项和信息不足时的处理方式。否则模型可能返回一大段自然语言，或者字段缺失，前端很难处理。

Schema 是前端消费 LLM 输出的关键边界。字段要少而明确，枚举值要稳定，UI 必须展示的字段应该 required。像 `severity`、`category` 这种字段不能让模型自由发挥，否则今天返回 `critical`，明天返回 `严重`，UI 和统计都会不稳定。

Tool calling 则是把外部能力变成受控接口。一个 tool 不只是一个函数名，还应该有 description、input schema、output schema、error shape 和 permission。尤其是读文件、写文件、运行命令、应用 patch 这类动作，要区分只读和高风险写操作，高风险动作需要用户确认。

流式结构化输出还有一个额外问题：chunk 不等于完整 JSON。不能每收到一段 chunk 就直接 `JSON.parse`，因为它可能只是半个字符串或半个数组元素。更稳的方式是让每个 stream event 都是完整结构，或者用 NDJSON，每行是一个完整 JSON 对象；如果做不到，就等完整响应结束后再 parse。

Golden cases 是 prompt/schema 的回归基线。它不一定一开始就要自动评分，人工 checklist 也可以。关键是每次修改 prompt、schema、tool calling 后，有一组固定案例能告诉你：字段有没有丢、类别有没有错、关键风险有没有命中、有没有出现不该出现的幻觉。

## Schema 设计原则

- UI 必须展示的字段设为 required。
- 固定取值用 union / enum。
- 不确定外部输入先校验，再转内部类型。
- 成功结果和错误结果不要混成松散对象。
- 需要长期演进时加 `schemaVersion`。
- 不要为了“灵活”把所有字段都 optional。

## Tool Calling 设计原则

一个 tool 至少要定义：

- `name`：工具名。
- `description`：什么时候应该使用。
- `input schema`：参数结构和 required 字段。
- `output schema`：成功返回结构。
- `error shape`：失败原因、错误码、可恢复建议。
- `permission`：是否只读，是否需要确认。

面试里可以强调：tool calling 的重点不是“模型会调用函数”，而是把外部能力收进有 schema、有权限、有错误边界的接口。

## Partial JSON 处理

不要这样答：

```ts
onChunk((chunk) => JSON.parse(chunk))
```

更稳的口径：

- 如果是完整 JSON：等响应结束后 parse。
- 如果要边流式边展示：让每个 event 都是完整结构。
- 如果用文本流：可以用 NDJSON，每行一个 JSON 对象。
- 如果必须解析 partial JSON：需要专门 parser 和错误恢复。

一句话：

> chunk 是传输分片，不是业务结构边界。

## Golden Cases 怎么设计

一条 golden case 至少包含：

- 输入场景。
- 期望最少 findings 数量。
- 必须出现的类别。
- 必须提到的关键点。
- 不应该出现的错误说法。

好的 case 要覆盖：

- 正常路径。
- 边界条件。
- 错误路径。
- 安全风险。
- 结构字段缺失。

## 结合当前 Demo 的版本

当前 Demo 已做：

- `ReviewFinding`
  - `filePath`
  - `severity`
  - `category`
  - `title`
  - `explanation`
  - `suggestion`
- `StructuredReviewOutput`
  - `schemaVersion`
  - `summary`
  - `findings`
- Diff Preview 展示结构化 findings。
- 每条 finding 展示 severity、category、explanation、suggestion。
- `goldenCases.ts` 定义 10 条 golden cases。
- Diff Preview 展示 Golden cases 区块，说明它们是 prompt/schema 回归基线。

当前仍是 mock structured output，不是真实模型输出；面试时要明确说，这一步证明的是前端 schema 和展示边界，后续接真实模型时还要加运行时校验和 parse error 兜底。

## 追问与应对

追问：为什么不用自然语言直接展示？

回答：自然语言可以展示给用户，但不适合驱动 UI 状态。文件路径、严重程度、类别、建议动作这些需要稳定字段，否则前端无法筛选、排序、绑定 diff 或做回归验证。

追问：字段为什么不能都 optional？

回答：如果 UI 必须展示 severity、title、suggestion，却把它们都设成 optional，前端就会到处判空，也无法保证输出质量。required 字段是 schema 契约的一部分。

追问：Tool calling 的失败怎么处理？

回答：tool 要有 error shape，不只是返回一个字符串。前端至少需要错误原因、是否可重试、是否需要用户处理，以及 request/run id 方便排查。

追问：为什么不能每个 chunk 都 parse？

回答：chunk 是网络分片，可能只是半个 JSON 字符串。直接 parse 会频繁失败。要么等完整响应后 parse，要么让每个 event 都是完整 JSON 结构。

追问：Golden cases 和单测有什么区别？

回答：单测验证确定性代码逻辑，golden cases 验证 prompt、schema、模型输出这类不稳定链路的行为是否退化。它更像 AI 功能的回归样例集。

追问：为什么现在只做 10 条，不做 20 条？

回答：第 5 周先做可演示闭环，证明结构和使用方式。当前 10 条已经覆盖正常、边界、错误和安全场景，后续可以继续扩到 20 条作为更完整的回归集。

## 不该怎么答

- 不要说“让模型返回 JSON 就稳定了”。
- 不要说“TypeScript 类型能保证 LLM 输出正确”。
- 不要每个 chunk 都直接 `JSON.parse`。
- 不要把 tool calling 说成模型随便调用函数。
- 不要只写 happy path golden cases。
- 不要把当前 mock structured output 说成真实模型接入。
- 不要为了灵活把 schema 字段全做 optional。

## 自测题

1. Prompt 和普通自然语言需求有什么区别？
2. 为什么结构化输出更适合前端消费？
3. `severity` 为什么应该用枚举值？
4. Tool schema 至少要包含哪些部分？
5. 为什么 chunk 不是 JSON 业务边界？
6. NDJSON 为什么适合流式结构化解析？
7. Golden cases 防止什么退化？
8. 一条 golden case 至少包含哪些字段？
9. 当前 Demo 做到了什么，没做到什么？

## 本卡新增作品集证据

- `A-todos/knowledge-points/05-prompt-tool-calling-structured-output.md`
- `A-todos/demo-design-notes/02-structured-stream-parsing.md`
- `A-todos/ai-code-review-workbench/src/types.ts`
- `A-todos/ai-code-review-workbench/src/mockData.ts`
- `A-todos/ai-code-review-workbench/src/goldenCases.ts`
- `A-todos/ai-code-review-workbench/src/structuredStreamParser.ts`
- `A-todos/ai-code-review-workbench/src/structuredStreamParser.test.ts`
- `A-todos/ai-code-review-workbench/src/components/DiffPreview.tsx`
