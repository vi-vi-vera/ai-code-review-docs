# TypeScript 数据建模

## 可能问法

- 你如何给一个复杂前端页面做 TypeScript 建模？
- 为什么 `role` / `status` 要用联合类型，而不是普通 string？
- 如何避免状态字段重复和不一致？
- AI Agent 页面里的 message、tool call、file change 怎么建模？

## 60 秒回答骨架

我会先按业务实体和状态生命周期建模，而不是一开始写一个很大的 `any` 对象。以 AI Code Review Workbench 为例，顶层是 `Run`，它有 `id`、`status`、`createdAt`、`updatedAt`。`Message`、`ToolCall`、`FileChange` 都通过 `runId` 归属到同一次 run。

状态字段会尽量用联合类型，比如 `RunStatus = 'idle' | 'running' | 'tooling' | 'failed' | 'cancelled' | 'done'`。这样 UI 分支更安全，非法状态会在编译期暴露。对于 `canRetry`、`canCancel` 这类 UI 能力，我不会重复存储，而是从 `run.status` 派生，避免 duplicate state。

## 通用原则

- 先找核心实体：谁是顶层对象，谁依附于谁。
- 用联合类型约束有限枚举值，如 role、status、type。
- 原始状态只存一份，派生状态用函数计算。
- 每个模型只表达自己的职责，不把所有字段塞进一个大对象。
- 对不确定输入用 `unknown`，在边界处校验后再使用。
- 类型命名要接近业务语言，方便面试和设计文档复用。

## 判断标准

- 有固定取值范围：用 union type，不用 string。
- 需要被多个实体引用：用 id 建立归属关系，如 `runId`。
- 从已有字段能算出来：不要再存一份。
- 接后端或 LLM 的不可信输出：先用 `unknown` 或 schema 校验，不直接信任。
- UI 展示状态和业务原始状态不同：拆成原始模型和 view state。

## 3 分钟深挖

当前 Demo 的建模分成两层。第一层是原始业务模型：`Run`、`Message`、`ToolCall`、`FileChange`、`PreviewState`。它们描述一次 Agent run 的核心数据：用户输入、assistant 回复、工具调用、文件建议和预览状态。

第二层是派生 UI 状态：`RunViewState`。比如 `isActive`、`canCancel`、`canRetry`、`canReviewResult` 都不是单独存储的字段，而是由 `run.status` 推导出来。这样后续状态机扩展时，只要修改 `getRunViewState`，UI 操作能力就能集中调整。

`ToolCall.status` 和 `RunStatus` 没有复用同一个类型，因为它们表达的生命周期不同。`RunStatus` 是一次任务的主状态，`ToolCall.status` 是单个工具调用的局部状态。强行合并会让模型看起来复用，实际语义变混乱。

`Message`、`ToolCall`、`FileChange` 都带 `runId`，是为了后续处理 SSE 和竞态。比如旧 run 的 chunk 回来时，可以检查 `chunk.runId === currentRun.id`，不匹配就丢弃，避免 stale response 覆盖当前页面。

## 结合当前 Demo 的版本

当前实现：

- `types.ts`
  - `RunStatus`
  - `Run`
  - `RunViewState`
  - `Message`
  - `ToolCall`
  - `FileChange`
  - `PreviewState`
- `mockData.ts`
  - `currentRun: Run`
  - mock messages / tool calls / file changes 都归属到 `currentRun.id`
- `runViewState.ts`
  - `getRunViewState(run)` 从 `run.status` 派生 UI 能力。

## 追问与应对

追问：为什么不用一个大对象表示整个页面？

回答：大对象短期方便，但会把 message、tool、diff、preview 的生命周期混在一起。拆成实体后，每个模块能独立演进，也更容易接后端接口和 SSE 事件。

追问：为什么 `ToolCall.status` 和 `RunStatus` 不是同一个类型？

回答：它们语义不同。run 是全局任务状态，tool call 是局部工具状态。比如 run 可以是 `tooling`，但某个 tool call 可以是 `success`，另一个还是 `running`。

追问：派生状态为什么不用存在 state 里？

回答：派生状态如果重复存储，很容易和原始状态不一致。比如 `run.status = failed` 但 `canRetry = false` 就是冲突。更好的方式是从 `run.status` 集中推导。

追问：LLM 返回的结构化数据怎么保证类型安全？

回答：TypeScript 只能约束编译期，不能保证运行时外部数据可信。后续需要在 SSE / LLM 输出边界加 schema 校验，比如 Zod 或手写 parser，校验通过后再转成内部类型。

## 常见坑

- 所有字段都用 `string`，导致非法状态进 UI。
- 为了省事用 `any`，后续接 SSE 或 LLM 输出时很难排查。
- 派生状态重复存储，产生状态不一致。
- 不区分全局 run 状态和局部 tool 状态。
- 后端返回什么就直接当内部模型用，缺少边界转换。
- 类型只服务代码，不服务面试表达和设计文档。

## 不该怎么答

- 不要说“TS 类型就是把接口字段抄一遍”。
- 不要说“用了 TypeScript 就天然安全”。
- 不要把所有状态都做成可选字段，最后到处判空。
- 不要把当前 mock 数据包装成真实后端 schema。
