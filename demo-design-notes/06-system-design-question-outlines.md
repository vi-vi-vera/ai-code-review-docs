# 系统设计题提纲：从一个 Demo 拆 5 道题

这份文档用于第 11 周后半段训练：同一个 AI Code Review Workbench，不只背一套答案，而是能根据题目重组重点。

## 1. 设计一个 AI Agent 工作台

### 目标 / 非目标

目标是让用户看到 AI 从接收任务、思考、调用工具到产出结果的完整过程，并能 cancel、retry、confirm 高风险操作。

非目标不是完整 IDE、不是真实模型训练、不是完整权限平台。

### 核心流程

```text
submit task
  -> create run
  -> stream assistant message
  -> update tool timeline
  -> produce structured result / file change
  -> user confirm / reject / retry
```

### 数据模型

- `Run`：一次 AI 任务。
- `Message`：对话内容。
- `ToolCall`：工具调用过程。
- `Artifact` 或 `FileChange`：AI 产物。
- `ReviewFinding`：结构化结论。

### 状态设计

- run：`idle / running / tooling / failed / cancelled / done`
- message：`streaming / done / error`
- tool：`pending / running / success / failed / skipped`

### 协议 / API

- `POST /api/chat`
- `POST /api/runs/:id/cancel`
- SSE：`run_created / message_delta / tool_status / done / error`

### 重点边界

- stale response：所有事件校验 run id。
- 安全：LLM 输出 sanitize，高危操作 confirm + 后端鉴权。
- 排查：requestId / runId 串日志。

### 60 秒开场

我会先把 AI Agent 工作台拆成任务生命周期和产物生命周期。任务用 `Run` 管，消息、工具、文件变更都挂在 run 下；产物预览可以独立，因为 run done 不代表 preview ready。协议上用 SSE 推流，前端按事件更新 Chat、Tool Timeline 和结果区，并用 run id 防止旧事件污染。安全上把 LLM 输出当外部输入处理，高危操作需要确认，权限由后端兜底。

## 2. 设计一个 Chat + Tool Call + File Diff + Preview 系统

### 目标 / 非目标

目标是让用户能边看 AI 回复，边看工具过程、文件 diff 和预览效果，并能选择 apply/reject。

非目标不是完整在线 IDE，也不是完整 patch 引擎。

### 核心流程

```text
user message
  -> assistant streaming
  -> tool status visible
  -> file changes generated
  -> selected file diff
  -> preview refresh
  -> apply / reject
```

### 数据模型

- `Message`：Chat 流式内容。
- `ToolCall`：工具执行和状态。
- `FileChange`：`id / path / type / oldContent / newContent / status`
- `PreviewState`：`previewId / version / status / fileId`

### 状态设计

Chat、Tool、Diff 都围绕同一个 run 更新，但 Preview 独立维护。

### 协议 / API

- SSE 推 message/tool/file/finding。
- apply/reject 可以是独立 command API。
- preview 可以通过 version 或 previewId 刷新。

### 重点边界

- run done 不等于 preview ready。
- apply 文件可能只刷新 preview，不重跑 run。
- iframe preview/postMessage 要校验 origin/source/type/payload/previewId。

### 60 秒开场

我会把系统分成四层：Chat 承接对话，Tool Timeline 展示执行过程，FileChange 管文件变更实体，PreviewState 管预览生命周期。它们都可以由同一个 run 产生，但 preview 不直接等同 run 状态。用户 apply 某个文件后，文件状态变成 applied，同时 preview version 增加并 refresh。iframe 与主应用通信要做 postMessage 白名单校验，避免旧 preview 或恶意消息覆盖状态。

## 3. 设计一个长对话消息流和虚拟列表

### 目标 / 非目标

目标是保证长对话、流式输出和自动滚动下页面仍然可用。

非目标不是实现完整 IM 系统，也不是富文本编辑器。

### 核心流程

```text
receive chunk
  -> append to current assistant message
  -> batch render
  -> keep scroll behavior stable
  -> old messages virtualized
```

### 数据模型

- `Message`：`id / runId / role / content / status / createdAt`
- `StreamState`：当前 active assistant message、buffer、abort controller。

### 状态设计

- streaming message 只更新当前 message。
- done 后 message 状态收口。
- stop/error 后旧 chunk 丢弃。

### 协议 / API

- SSE 或 fetch stream 推 `message_delta / done / error`。
- 前端 parser 处理半包和多 frame。

### 性能重点

- chunk batching，减少每个 chunk 都触发整页渲染。
- `MessageList / MessageItem` memo。
- 超长列表虚拟化。
- 长代码块折叠。
- 自动滚动节流，只在用户接近底部时跟随。

### 60 秒开场

我会先区分数据正确性和渲染性能。正确性上，chunk 要追加到同一条 assistant message，done/error/stop 后要收口，retry 后旧 run 的 chunk 不能写入新消息。性能上，长对话风险来自 DOM 节点过多、chunk 高频更新、长文本布局和自动滚动。我会把消息列表拆成 memoized item，再做 chunk batching 和虚拟列表，确保输入框变化或新 chunk 不导致整页无意义重渲染。

## 4. 设计一个前端文件变更管理与预览刷新系统

### 目标 / 非目标

目标是把 AI 生成的文件修改当成可 diff、可确认、可拒绝、可回滚的实体管理。

非目标不是完整 Git 客户端，也不是生产级 patch apply。

### 核心流程

```text
receive file changes
  -> show file tree
  -> select file
  -> show diff
  -> confirm apply / reject
  -> refresh preview
  -> optional rollback
```

### 数据模型

- `FileChange`：`id / path / type / oldContent / newContent / status`
- `PreviewState`：`status / previewId / version / fileId`
- `ApplyCommand`：用户确认后的操作命令。

### 状态设计

- file：`suggested / applied / rejected`
- preview：`idle / starting / ready / refreshing / error`

### 协议 / API

- `POST /api/file-changes/:id/apply`
- `POST /api/file-changes/:id/reject`
- preview refresh 可由 apply 后触发。

### 重点边界

- apply 前展示影响文件、操作类型、风险、回滚提示。
- reject 不等于失败，是用户选择不采纳。
- rollback 需要保留 oldContent 或 patch 反向信息。

### 60 秒开场

我不会把文件变更当成一段字符串展示，而会建模成 `FileChange` 实体。列表负责展示所有变更，选中文件后展示 diff，用户确认 apply 后更新文件状态，并触发 preview refresh。run 和 preview 是两个生命周期：run 可能已经 done，但 preview 仍可能 refreshing。为了支持撤销，apply 前要保存 oldContent 或反向 patch；为了安全，高危操作前端只做透明确认，真正权限由后端校验。

## 5. 设计一个多端 AI 助手页面

### 目标 / 非目标

目标是在桌面端和移动端都能完成 AI 对话、工具过程查看、结果确认和异常收口。

非目标不是多端实时协同，也不是所有复杂 IDE 能力搬到移动端。

### 核心流程

```text
desktop: chat + timeline + result split layout
mobile: chat first -> details drawer -> result detail
```

### 数据模型

核心模型不随端变化，仍然是 `Run / Message / ToolCall / FileChange / Finding`。

### 状态设计

同一份状态，不同端做不同信息架构：

- 桌面端：三栏并行展示。
- 移动端：主流程优先，详情用 drawer / tabs。

### 协议 / API

协议保持一致，端上只改变展示和交互密度。

### 重点边界

- 移动端不能隐藏高危确认。
- Timeline 可以折叠，但关键状态必须可见。
- 长 diff 在移动端需要摘要、文件级入口、按需展开。

### 60 秒开场

我会先保证数据模型和协议端无关，再针对不同屏幕设计信息架构。桌面端适合 Chat、Timeline、Diff Preview 三栏并行；移动端应该让 Chat 和当前 run 状态优先，工具详情、文件 diff、findings 通过 tabs 或 drawer 进入。安全确认不能因为移动端空间小就省略，高危操作仍然要展示影响范围和确认按钮。性能上移动端更需要按需渲染、折叠长 diff 和减少高频重排。

