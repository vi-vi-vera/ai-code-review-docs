# 结构化流式解析设计笔记

## 目标

让 AI Code Review Workbench 后续可以把 LLM 输出从自由文本升级成稳定的结构化事件流，并逐步渲染到 Review findings、Tool Timeline 和 Diff Preview。

本设计只定义前端解析边界，不接真实模型，不实现完整 parser。

## 问题

流式输出里的 `chunk` 是传输分片，不是业务结构边界。

不能假设每个 chunk 都是合法 JSON：

```text
{"type":"finding_added","payload":{"filePath":"src/App
```

如果前端对每个 chunk 直接 `JSON.parse`，会遇到：

- 半个字符串。
- 半个对象。
- 半个数组元素。
- JSON 和普通文本混在一起。
- stream error 时只有半个结构。

## 不采用的方案

### 每个 chunk 直接 parse

不采用：

```ts
onChunk((chunk) => {
  const event = JSON.parse(chunk)
  applyEvent(event)
})
```

原因：

- chunk 不保证完整。
- parse error 会频繁发生。
- 错误恢复复杂。
- UI 容易进入半更新状态。

### 要求模型输出一个巨大 JSON，并边生成边解析

不作为第 5 周方案。

原因：

- 整体 JSON 未结束前不合法。
- 数组和字符串容易被切断。
- 真正增量 JSON parser 超出当前 Demo 需要。

## 推荐方案：NDJSON 事件流

第 5 周推荐把结构化 review stream 设计成 NDJSON：

```text
{"type":"summary_delta","runId":"run-1","content":"Found 3 issues."}
{"type":"finding_added","runId":"run-1","payload":{"id":"finding-1","filePath":"src/App.tsx","severity":"high","category":"bug","title":"Stale response risk","explanation":"...","suggestion":"..."}}
{"type":"finding_added","runId":"run-1","payload":{"id":"finding-2","filePath":"src/hooks/useReviewStream.ts","severity":"medium","category":"maintainability","title":"Stream boundary","explanation":"...","suggestion":"..."}}
{"type":"review_done","runId":"run-1"}
```

规则：

- 每一行是一个完整 JSON event。
- 前端按换行切分。
- 缓冲区只保留最后一段未完成行。
- 只有完整行才 parse。
- parse 失败进入 `failed` 或 `parse_error` 状态。

## 事件类型

```ts
type ReviewStreamEvent =
  | {
      type: 'summary_delta'
      runId: string
      content: string
    }
  | {
      type: 'finding_added'
      runId: string
      payload: ReviewFinding
    }
  | {
      type: 'tool_status_changed'
      runId: string
      toolId: string
      status: ToolCall['status']
    }
  | {
      type: 'review_done'
      runId: string
    }
  | {
      type: 'review_error'
      runId: string
      error: {
        code: string
        message: string
        retryable: boolean
      }
    }
```

## 前端解析流程

```text
chunk arrives
-> append to buffer
-> split by "\n"
-> keep last unfinished line in buffer
-> parse complete lines
-> validate event shape
-> check runId
-> apply event to UI state
```

关键点：

- parse 前先确认是完整行。
- parse 后还要做 shape 校验。
- 写 UI 前必须校验 `runId`。
- `review_done / review_error / cancel` 后不再接收旧事件。

## 状态映射

| event | UI 更新 |
|---|---|
| `summary_delta` | append 到 assistant message 或 review summary |
| `finding_added` | append 到 structured findings |
| `tool_status_changed` | 更新 Tool Timeline |
| `review_done` | run 进入 `done` |
| `review_error` | run 进入 `failed`，展示错误和 retry |

## 错误处理

### parse error

处理：

- 停止继续应用当前 event。
- 标记当前 run failed。
- 展示 “Structured output parse failed”。
- 保留 raw line 片段用于排查。

### schema invalid

处理：

- 不把 invalid event 写入 UI。
- 标记当前 run failed 或降级到 text-only。
- 展示缺失字段，例如 `missing severity`。

### stale event

处理：

- 如果 `event.runId !== activeRun.id`，直接丢弃。
- 如果 active run 已经 `done / failed / cancelled`，直接丢弃。

## 降级方案

如果结构化解析失败，前端可以降级：

- 保留 assistant 原始文本。
- 不展示新增 finding。
- Tool Timeline 标记结构化解析失败。
- 用户可以 retry。

不要做：

- 把不完整结构强行展示成 finding。
- 静默吞掉错误，让用户以为 review 成功。

## 和当前 Demo 的关系

当前 Demo 已有：

- `ReviewFinding`
- `StructuredReviewOutput`
- `structuredReviewOutput`
- Diff Preview structured findings 展示
- `goldenCases.ts`
- Golden cases 轻量展示

当前已补最小代码：

- `structuredStreamParser.ts`
  - `ReviewStreamEvent`
  - `parseNdjsonChunk(previousBuffer, chunk)`
  - `NdjsonParseError`
  - 基础 event shape 校验
- `structuredStreamParser.test.ts`
  - 覆盖跨 chunk 拼接。
  - 覆盖完整 `finding_added` event。
  - 覆盖 invalid JSON。
  - 覆盖 invalid event shape。

后续如果继续做 Demo 增量，可以添加：

- `mockStructuredReviewEvents`
- `finding_added` mock stream
- parse error mock

但第 5 周当前阶段仍不接真实模型，不实现完整 parser runner。

## 面试回答骨架

> 我不会把 stream chunk 当成 JSON 业务边界。chunk 只是传输分片，可能是半个对象或半个字符串。更稳的设计是让服务端输出 NDJSON 或事件流，每一行是一个完整 JSON event。前端维护 buffer，按换行切分，只 parse 完整行，然后做 schema 校验、runId 校验，再写入 UI。解析失败时不强行展示半结构，而是进入 parse error 或降级为文本展示，并保留 raw line 方便排查。
