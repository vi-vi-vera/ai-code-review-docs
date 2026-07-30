# 第 4 周知识点：Tool Timeline 与 AI 产品 UX

## 1. Tool Timeline 是什么

### 核心概念

Tool Timeline 是把 AI Agent 的执行过程按步骤展示给用户的界面模式。

它通常展示：

- AI 准备做什么。
- 正在调用哪个工具。
- 工具输入是什么。
- 工具输出是什么。
- 哪一步成功、失败或被跳过。
- 用户下一步可以做什么。

### 解决的问题

AI 产品如果只显示一个 loading，用户不知道系统是在思考、调用工具、等待网络、失败重试，还是卡住了。

Tool Timeline 的价值是把黑盒过程变成可理解过程，让用户知道：

- 当前进度在哪里。
- 等待是否合理。
- 失败发生在哪一步。
- 是否需要用户介入。

### 面试说法

AI 产品的等待不是普通 loading。Agent 可能会经历 plan、tool call、observe、generate 多个阶段。Tool Timeline 的作用是把这些阶段可视化，让用户知道 AI 正在做什么、做到哪里、失败在哪里，以及下一步能不能重试或人工处理。

## 2. 常见状态定义

### pending

表示步骤已经被计划，但还没开始执行。

适合文案：

- Waiting to run
- Queued
- Ready when previous step finishes

设计要点：

- 不要让 pending 看起来像失败。
- 要表达“还没轮到它”，不是“系统没响应”。

### running

表示步骤正在执行。

适合文案：

- Running
- Reading files
- Checking diff
- Calling tool

设计要点：

- running 要有明确进行中反馈。
- 长时间 running 需要补充说明、耗时、可取消入口。

### success

表示步骤已完成，结果可查看。

适合文案：

- Completed
- Found 3 files
- Diff generated
- Preview ready

设计要点：

- success 不只是绿色勾，要尽量补结果摘要。
- 用户应该能展开查看输入输出或关键结果。

### failed

表示步骤尝试执行但失败。

适合文案：

- Failed to read file
- Tool failed
- Preview build failed
- Retry available

设计要点：

- failed 需要解释原因。
- failed 要给下一步：retry、查看日志、修改输入、跳过。
- 不要只写 Error。

### skipped

表示步骤没有执行，通常是因为用户取消、前置失败或当前路径不再需要。

适合文案：

- Skipped after cancellation
- Skipped because run was stopped
- Not needed for this result

设计要点：

- skipped 和 failed 必须区分。
- skipped 不一定是坏事。
- 用户主动取消导致的 skipped，不应该用错误语气。

## 3. failed 和 skipped 的区别

### failed

failed 是“系统尝试做了，但没成功”。

用户感知：

- 系统出问题了。
- 可能需要重试或排查。
- 需要知道失败原因。

### skipped

skipped 是“这一步没有执行”。

用户感知：

- 可能是用户取消导致。
- 可能是前置条件不满足。
- 可能是当前流程不需要。

### 面试说法

failed 和 skipped 的核心区别是责任和语义。failed 是系统执行失败，需要解释原因和恢复路径；skipped 是步骤没有执行，可能是用户取消或流程分支导致，不应该用错误语气。两者如果混用，用户会误判系统稳定性。

## 4. 渐进披露

### 核心概念

渐进披露是默认展示最重要信息，把细节收起来，用户需要时再展开。

Tool Timeline 里常见分层：

- 默认：步骤名、状态、简短结果。
- 展开：输入参数、输出摘要、错误信息。
- 深层：原始日志、trace id、request id。

### 为什么需要

Agent 执行过程信息量很大。如果全部展开，用户会被日志淹没；如果完全不展示，用户又无法判断进展和问题。

### 判断标准

- 普通用户默认只看状态和摘要。
- 开发者需要时能展开细节。
- 错误时优先展示可行动信息。
- 原始日志放到二级或三级，不抢主视图。

### 常见误区

- 默认展示所有 JSON 和日志。
- 只展示一个图标，没有可解释信息。
- 失败时把最关键的原因藏太深。
- 展开内容没有结构，像日志堆。

## 5. 等待感设计

### 核心概念

等待感设计是让用户理解等待是有进展、有原因、可控制的。

AI 产品中常见等待阶段：

- 首 token 前：需要告诉用户任务已开始。
- 生成中：需要持续反馈内容或进度。
- 工具执行中：需要展示当前工具和状态。
- 长耗时：需要提供取消、重试或说明。

### 好的等待反馈

- 有阶段感。
- 有持续变化。
- 有用户可控入口。
- 有失败兜底。

### 差的等待反馈

- 只有一个 spinner。
- 不知道还要等多久。
- 不知道系统在做什么。
- 无法取消。
- 失败后只显示 Error。

## 6. 用户掌控感

### 核心概念

用户掌控感是让用户觉得 AI 在帮自己工作，而不是替自己失控操作。

常见设计：

- cancel：停止当前生成或工具链。
- retry：失败或取消后重新尝试。
- confirm：敏感操作执行前确认。
- reject：拒绝 AI 建议。
- undo：可恢复上一步。
- inspect：查看工具输入输出。

### 判断标准

- AI 是否会执行不可逆操作？
- 用户是否能理解 AI 做了什么？
- 用户是否能停止、重试或撤销？
- 失败后是否有下一步？
- 高风险操作是否需要二次确认？

### 面试说法

AI 产品不能只追求自动化。越是涉及代码修改、部署、权限、数据删除这类高风险动作，越需要用户掌控感。前端要提供过程透明、取消、重试、确认和回滚入口，让用户知道 AI 做了什么，也能在关键节点接管。

## 7. 状态文案设计

### 好文案的标准

- 具体：说明发生了什么。
- 可行动：告诉用户下一步。
- 不甩锅：避免只写 unknown error。
- 区分语义：cancel、failed、skipped 不混用。
- 和状态一致：文案不能和 UI 状态冲突。

### 示例

| 状态 | 不推荐 | 推荐 |
|---|---|---|
| pending | Loading | Waiting for previous step |
| running | Processing | Checking changed files |
| success | Done | Checked 4 changed files |
| failed | Error | Failed to read file. Retry available |
| skipped | Error | Skipped because generation was stopped |

## 8. Tool 输入输出展示

### 输入展示

适合展示：

- 工具名称。
- 关键参数。
- 目标文件或资源。
- 用户可理解的操作摘要。

不适合默认展示：

- 大段 JSON。
- 敏感字段。
- 内部 token。
- 噪声日志。

### 输出展示

适合展示：

- 成功摘要。
- 失败原因。
- 关键结果。
- 可继续操作。

### 安全注意

- 敏感参数需要脱敏。
- 工具输出可能包含不可信内容。
- LLM 或工具返回的 HTML / Markdown 需要安全渲染。

## 9. 面试常见问法

- AI 产品为什么不能只显示 loading？
- Tool Timeline 应该展示哪些信息？
- failed 和 skipped 的区别是什么？
- Agent 工具调用失败后，前端要怎么设计？
- 怎样让用户对 AI 自动化过程有掌控感？
- Tool call 的输入输出要不要全部展示？

## 10. 60 秒回答模板

AI Agent 产品里的 loading 不是单一状态，因为一次任务可能包含生成、工具调用、文件读取、构建、预览等多个步骤。我会用 Tool Timeline 展示这些步骤的状态，比如 pending、running、success、failed、skipped。

默认只展示步骤名、状态和结果摘要，细节通过展开查看，这样既能让用户知道 AI 在做什么，也不会被日志淹没。失败时要区分 failed 和 skipped：failed 是执行了但失败，需要原因和 retry；skipped 是没有执行，可能是用户取消或流程分支导致，不应该用错误语气。

同时，AI 产品要给用户掌控感。像 cancel、retry、confirm、reject、undo 这些入口，能让用户在关键节点接管，而不是把高风险操作完全交给 AI 自动执行。

## 11. 常见误区

- 把 Agent 的复杂执行过程简化成一个 spinner。
- failed 和 skipped 文案混用。
- 默认展开所有日志，主界面变得难以阅读。
- 错误态只写 Error，没有原因和下一步。
- 高风险操作没有确认入口。
- 用户取消后还用失败文案吓用户。
- 展示工具输入输出时泄露敏感参数。
- 为了炫技做复杂动画，但状态语义不清。

## 12. 自测题

- Tool Timeline 解决的核心问题是什么？
- 为什么 AI 产品不能只显示一个 loading？
- pending 和 running 的区别是什么？
- failed 和 skipped 的区别是什么？
- 什么信息应该默认展示，什么信息应该折叠？
- 失败文案为什么必须给下一步？
- 用户掌控感通常由哪些交互提供？
