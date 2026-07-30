# Diff / Preview 状态同步设计笔记

## 目标

让 AI Code Review Workbench 能把 AI 生成的文件变更，稳定串到文件列表、diff 视图和 preview 状态中。

本设计解决：

- 文件树、diff、preview 如何围绕同一个 file change 联动。
- apply 文件后 preview 如何刷新。
- iframe preview 消息如何避免旧状态覆盖新状态。

本设计不解决：

- 不做完整在线 IDE。
- 不做真实文件系统。
- 不做完整 patch apply 引擎。
- 不做真实 sandbox 平台。
- 不做复杂 HMR / live reload。

## 核心实体

### FileChange

文件变更实体，至少包含：

- `id`
- `path`
- `type`
- `oldContent`
- `newContent`
- `status`

它是文件列表、diff、apply/reject 和 preview 联动的共同对象。

### selectedFileId

本地 UI 状态，表示当前用户正在查看哪个文件。

文件列表点击后更新 `selectedFileId`，diff 区根据它展示对应文件的 old/new 内容。

### PreviewState

preview 独立状态，常见状态：

- `idle`
- `starting`
- `ready`
- `refreshing`
- `error`

preview 不应该直接塞进 `run.status`。run 表示 AI 任务生命周期，preview 表示产物预览生命周期，两者可能不同步。

### ActivePreview

当前 Demo 使用的扩展 preview 状态：

- `status`
- `fileId`
- `previewId`
- `version`

`previewId / version` 用来识别当前有效 preview，防止旧 iframe 或旧请求晚到后覆盖新状态。

### PreviewMessage

iframe preview 向主应用发送的最小消息：

- `preview_ready`
- `preview_error`
- `preview_route_changed`

主应用接收后必须校验：

- `origin`
- `source`
- `type`
- `payload`
- `previewId`

## 状态流

### 选择文件

```text
click file row
-> update selectedFileId
-> diff renders selected file
-> preview panel points to selected file
```

### Apply 文件

```text
click Apply change
-> confirm modal shows file / operation / risk / rollback / permission
-> user confirms
-> update FileChange.status to applied
-> preview enters refreshing
-> create next previewId / version
-> mock ready returns
-> if version still current, preview enters ready
```

### Preview message

真实 iframe 通信应是：

```text
iframe posts message
-> validate origin
-> validate source
-> validate message type
-> validate payload shape
-> validate previewId / version
-> update PreviewState
```

如果任一校验失败，丢弃消息，不写 UI 状态。

## 竞态防护

主要风险：

- 用户连续 apply 多个文件。
- 旧 iframe reload 后继续发送 `preview_ready`。
- 新 preview 已经 refreshing，旧 preview 的 error 晚到。
- run retry 后旧 run 的 preview 消息仍然返回。

防护方式：

- 每次刷新生成新的 `previewId / version`。
- ready/error 回来时校验当前 active preview。
- postMessage 校验 origin、source、type、payload。
- 不让旧 preview message 直接改 `PreviewState`。

## 当前 Demo 对应

当前已实现：

- `DiffPreview.tsx`
  - `selectedFileId`
  - `ActivePreview`
  - `handleSelectFile`
  - `refreshPreview`
  - mock iframe preview
- `previewMessage.ts`
  - `PreviewMessage`
  - `validatePreviewMessage`
- `previewMessage.test.ts`
  - valid preview ready
  - invalid origin
  - invalid source
  - invalid shape
  - stale preview id

## 面试回答骨架

> 我会把文件变更建成 `FileChange` 实体，而不是只展示 diff 字符串。文件列表负责选择文件，diff 展示 selected file，preview 独立维护自己的状态。apply 后会更新文件状态，并触发 preview refreshing。preview 刷新时生成新的 previewId 或 version，iframe 通过 postMessage 回传 ready/error 时，主应用要校验 origin、source、type、payload 和 previewId，只接受当前 preview 的消息，避免旧 preview 覆盖新状态。
