# 第 11 周知识点：系统设计与项目故事

## 1. 本周目标

第 11 周解决的问题是：把前 10 周做过的 Demo、知识点、面试卡，转成面试现场能讲清楚的系统设计和项目故事。

本周不做：

- 不继续无限加 Demo 功能。
- 不做第二个作品集项目。
- 不把系统设计讲成组件列表。
- 不把项目故事讲成流水账。
- 不把 QPilot / guild_web / guild_mp 硬包装成没有参与过的内容。
- 不追求一次写完所有英文稿。

本周要掌握：

- 前端系统设计答题框架。
- AI Agent / Code Review 工作台系统设计。
- Chat + Tool Timeline + Diff + Preview 如何串成系统。
- trade-off 怎么讲。
- 项目故事 1 分钟结构。
- 项目故事 3 分钟结构。
- 如何从“我做了功能”升级到“我解决了什么问题”。
- 如何用 Demo 证据支撑面试表达。

边界提醒：

> 第 11 周目标是把前 10 周 Demo 和知识沉淀转成系统设计与项目表达，不继续无止境加功能。

## 2. 系统设计不是画组件图

前端系统设计不是只回答：

- 有哪些组件。
- 用什么状态库。
- UI 怎么排版。
- 接口怎么调。

更完整的回答要覆盖：

- 目标和非目标。
- 用户流程。
- 核心数据模型。
- 状态机和状态归属。
- 协议和事件格式。
- 安全边界。
- 性能风险。
- 测试和排查。
- trade-off 和后续演进。

面试说法：

> 我会先明确产品目标和非目标，再围绕核心用户流程拆数据模型、状态流、协议、安全、性能和排查，而不是一上来列组件。

## 3. 前端系统设计答题框架

可以按 8 步回答。

### 1. Clarify

先确认问题范围。

要问：

- 面向什么用户？
- 核心任务是什么？
- 是否需要实时流式？
- 是否涉及文件修改或敏感操作？
- 是否要求多端或协作？

### 2. Goal / Non-goal

说清做什么和不做什么。

例子：

- 目标：支持 AI review、流式反馈、工具过程展示、diff 预览、确认应用。
- 非目标：不做完整 IDE、不做真实在线编辑器、不做完整权限平台。

### 3. User Flow

按用户路径讲：

```text
submit review
  -> create run
  -> stream message/tool event
  -> inspect findings
  -> preview file change
  -> apply/reject/cancel/retry
  -> debug with run id
```

### 4. Data Model

说核心实体。

AI Code Review Demo 里至少有：

- `Run`
- `Message`
- `ToolCall`
- `FileChange`
- `PreviewState`
- `ReviewFinding`

### 5. State Ownership

说明状态放哪里。

要区分：

- run 顶层状态。
- message 流式状态。
- tool timeline 状态。
- file change 状态。
- preview 独立状态。
- 派生状态，比如 `canRetry / canCancel`。

### 6. Protocol / API

说明事件和接口。

例子：

- `POST /api/chat`
- `GET /api/health`
- `POST /api/runs/:id/cancel`
- SSE events：
  - `run_created`
  - `tool_status`
  - `message_delta`
  - `done`
  - `error`

### 7. Quality

讲非功能要求：

- stale response 防护。
- cancel / retry / failed。
- sanitize。
- postMessage 校验。
- 长消息 / 长 diff 性能。
- parser / validator / state machine 单测。
- request id / run id 排查。

### 8. Trade-off

讲取舍：

- SSE vs WebSocket。
- mock preview vs real runtime preview。
- 前端 confirm vs 后端权限校验。
- 内存 Map vs 数据库。
- README checklist vs 完整监控平台。

## 4. AI Code Review Workbench 5 分钟系统设计骨架

### 0-30 秒：目标和非目标

这是一个面向开发者的 AI Code Review 工作台。用户提交 review 请求后，系统流式展示 assistant 分析、tool 调用过程、结构化 findings、文件 diff 和 preview，并支持 cancel、retry、apply/reject。

非目标是完整 IDE、完整后端平台、真实模型训练、完整权限系统。

### 30-90 秒：用户流程

核心流程是：

```text
用户提交 review
  -> 创建 run
  -> SSE 推送 message/tool/finding
  -> Chat 和 Tool Timeline 更新
  -> 用户查看 diff 和 preview
  -> 用户 confirm apply 或 reject
  -> 出错时可 retry/cancel，并用 run id 排查
```

### 90-150 秒：数据模型

我会以 `Run` 作为中心实体。

- `Run` 表示一次 AI 任务。
- `Message` 表示用户、assistant、tool 消息。
- `ToolCall` 表示工具执行过程。
- `FileChange` 表示文件变更建议。
- `PreviewState` 表示预览状态，独立于 run。
- `ReviewFinding` 表示结构化 review 结果。

### 150-230 秒：状态与协议

run 有 `idle / running / tooling / failed / cancelled / done`。

消息有 `streaming / done / error`。

前端通过 SSE 消费：

- `run_created`
- `tool_status`
- `message_delta`
- `done`
- `error`

所有事件都带 run id。前端消费前先校验 run id，避免旧响应污染当前 UI。

### 230-300 秒：安全、性能、排查和取舍

安全上，LLM 输出按外部输入处理，渲染前 sanitize；敏感操作需要 confirm，但最终权限由后端校验。preview iframe 和 postMessage 要校验 origin、source、type、payload 和 preview id。

性能上，长消息、长日志、长 diff 是风险点；可以通过 memo、折叠、虚拟列表、批量更新来优化。

排查上，用 request id / run id 串浏览器 Network、SSE event、后端日志、tool/model 链路。

取舍上，当前 Demo 使用最小 Node SSE backend 和内存 Map，是为了证明闭环；真实生产会补数据库、权限、event buffer、监控和部署配置。

## 5. 五道系统设计题覆盖点

### 题 1：设计一个 AI Agent 工作台

要覆盖：

- Chat 输入和历史。
- Agent run 状态。
- Tool Timeline。
- 任务取消/重试。
- 工具权限和确认。
- 失败解释。
- 日志和 run id 排查。

关键词：

```text
Run / Message / ToolCall / State Machine / Confirm / Audit / Retry
```

### 题 2：设计 Chat + tool call + file diff + preview 系统

要覆盖：

- Chat stream。
- Tool Timeline。
- Structured findings。
- FileChange。
- Diff Preview。
- PreviewState。
- postMessage validator。
- Apply/reject/rollback。

关键词：

```text
SSE / FileChange / PreviewState / postMessage / Apply Confirm
```

### 题 3：设计长对话消息流和虚拟列表

要覆盖：

- message 数据结构。
- streaming message append。
- abort / retry。
- 长消息渲染性能。
- 虚拟列表。
- 自动滚动。
- chunk batching。
- markdown 渲染安全。

关键词：

```text
Streaming / Virtual List / Auto Scroll / Batching / Memo
```

### 题 4：设计前端文件变更管理与预览刷新系统

要覆盖：

- FileChange 实体。
- 文件树。
- diff。
- apply/reject 状态。
- preview refresh。
- preview id / version。
- iframe sandbox。
- rollback 设计。

关键词：

```text
FileChange / Diff / Preview Version / Sandbox / Rollback
```

### 题 5：设计一个多端 AI 助手页面

要覆盖：

- mobile / desktop layout。
- shared run state。
- URL state。
- responsive UI。
- long task feedback。
- interrupted session recovery。
- permissions。
- accessibility basic。

关键词：

```text
Responsive / Shared State / Session Recovery / Permission
```

## 6. Trade-off 怎么讲

trade-off 不是说“都可以”。

要用这个结构：

```text
我选 A，因为当前目标是 X；
B 的优势是 Y，但当前阶段代价是 Z；
如果进入生产或规模扩大，我会演进到 B。
```

例子 1：SSE vs WebSocket

> 我选 SSE，因为当前是服务端向前端单向推送生成结果，SSE 简单、符合 HTTP、易于 Demo 闭环。WebSocket 更适合高频双向协作，但需要额外连接管理和协议设计，当前阶段不是必要复杂度。

例子 2：内存 Map vs 数据库

> 我选内存 Map，因为第 9 周目标是打通最小闭环，证明 run、event、cancel、日志字段。生产环境会换成数据库或持久化存储，并补事件恢复和权限校验。

例子 3：前端 confirm vs 后端权限

> 前端 confirm 解决透明度和防误触，不能替代权限控制。真正是否允许 apply patch、写文件、运行命令，必须由后端校验。

## 7. 项目故事不是功能流水账

不好的说法：

> 我做了 Chat、Timeline、Diff、Preview、SSE、测试、README。

更好的说法：

> 我做的是一个 AI Code Review 工作台，目标是解决 AI 执行过程不可见、流式状态容易乱、LLM 输出不稳定、文件变更需要确认和排查困难的问题。我用 Run 作为中心实体，把 Chat、Tool Timeline、Diff Preview、SSE、结构化输出、安全确认和排查手册串成一个可演示闭环。

项目故事要回答：

- 背景是什么？
- 问题是什么？
- 你负责什么？
- 方案是什么？
- 难点是什么？
- 结果是什么？
- 你学到了什么？

## 8. 1 分钟项目故事结构

用 6 句话。

```text
1. 项目是什么。
2. 用户/业务问题是什么。
3. 我负责什么。
4. 我怎么设计。
5. 解决了什么关键问题。
6. 结果和沉淀是什么。
```

模板：

> 这是一个面向开发者的 AI Code Review 工作台。它解决的问题是，AI review 不只是返回一段文本，还需要展示执行过程、文件变更、安全确认和排查信息。我主要负责前端架构和最小全链路闭环，包括 Run 状态机、流式 Chat、Tool Timeline、Diff Preview、结构化输出、安全确认和最小 SSE 后端接入。设计上我以 Run 作为中心实体，所有 message、tool call、file change 都围绕 run id 同步，避免 stale response。项目里比较关键的是流式事件、取消重试、LLM 输出安全、preview 状态和排查链路。最后 Demo 可以本地跑通，并沉淀了测试、性能、安全、部署排查和系统设计面试材料。

## 9. 3 分钟项目故事结构

3 分钟可以展开成：

1. 背景和目标。
2. 核心架构。
3. 两个技术难点。
4. 取舍和边界。
5. 结果和反思。

模板：

```text
背景：为什么做这个项目。
目标：要证明哪些能力。
架构：Run / Message / ToolCall / FileChange / PreviewState。
难点 1：流式状态和 stale response。
难点 2：LLM 输出安全和敏感操作确认。
难点 3：diff/preview/postMessage 状态同步。
取舍：SSE、mock preview、最小后端、README 排查。
结果：Demo 可跑、测试覆盖、面试卡和复盘。
反思：哪些是 mock，哪些生产要补。
```

## 10. QPilot / guild_web / guild_mp 怎么讲

原则：

- 讲真实参与边界。
- 不夸大 ownership。
- 用问题、动作、结果表达。
- 和目标岗位能力关联。

### QPilot

适合讲：

- AI Agent 页面。
- run / message / tool 状态。
- AI coding 协作。
- 复杂状态和用户掌控感。

### guild_web

适合讲：

- 前端工程化。
- 复杂业务页面。
- 状态、权限、表单、列表。
- 跨团队协作。

### guild_mp

适合讲：

- 多端或小程序体验。
- 业务流程。
- 兼容性和端能力限制。

边界说法：

> 这些真实项目我会按实际参与范围讲，不把参考过的东西包装成自己完整负责。作品集 Demo 用来证明我对 AI 产品型前端链路的系统理解。

## 11. 系统设计回答的常见坑

- 一上来画组件，不问目标。
- 只讲 UI，不讲数据模型。
- 只讲 happy path，不讲 cancel / retry / failed。
- 只讲前端，不讲协议和后端边界。
- 不讲安全和权限。
- 不讲性能风险。
- 不讲排查和可观测。
- trade-off 只说“看情况”。
- 把 Demo mock 说成生产系统。
- 项目故事变成功能清单。

## 12. 面试回答模板

如果被问“设计一个 AI Code Review 工作台”，可以这样开头：

我会先把它定义成一个 AI Agent 类工作台。用户提交 review 任务后，系统创建 run，通过 SSE 流式返回 assistant message、tool status 和结构化 finding。前端用 Chat 展示对话，用 Tool Timeline 展示 AI 正在做什么，用 Diff Preview 展示文件级修改，并提供 apply/reject/cancel/retry。

数据模型上，我会以 Run 为中心，Message、ToolCall、FileChange 都挂在 Run 下。PreviewState 独立出来，因为 run done 不代表 preview 已经 ready。状态上用显式 run status 和 message status，避免多个 boolean 导致互斥状态混乱。

质量上，我会处理几个边界：流式 chunk 需要 parser，cancel/retry 要防 stale response，LLM 输出要 sanitize，敏感操作要 confirm 且后端校验权限，iframe preview/postMessage 要校验 origin/source/payload，长消息和长 diff 要考虑性能，线上排查用 request id / run id 串日志。

当前 Demo 会先用 SSE 和最小 Node backend 打通闭环，生产再补数据库、权限、event buffer、监控和部署配置。

## 13. 自测题

1. 前端系统设计题为什么不能一上来讲组件？
2. 设计 AI Code Review 工作台时，目标和非目标分别是什么？
3. 为什么 Run 是中心实体？
4. PreviewState 为什么不直接塞进 run.status？
5. SSE vs WebSocket 怎么做 trade-off？
6. 前端 confirm 和后端权限校验是什么关系？
7. 系统设计里如何讲测试、性能和排查？
8. 项目故事 1 分钟应该包含哪 6 句话？
9. 项目故事为什么不能只列功能？
10. QPilot / guild_web / guild_mp 应该如何守住真实参与边界？
