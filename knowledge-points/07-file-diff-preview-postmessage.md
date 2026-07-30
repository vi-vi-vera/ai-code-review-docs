# 第 7 周知识点：File Diff / Preview / postMessage

## 1. 本周目标

第 7 周解决的问题是：AI 生成文件变更后，前端如何把文件树、diff、preview 串成一个可理解、可验证、可排查的闭环。

本周不做：

- 不做完整在线 IDE。
- 不做真实文件系统。
- 不做完整 patch apply 引擎。
- 不做完整 sandbox 平台。
- 不做复杂 HMR 系统。

本周要掌握：

- file change 模型。
- 文件树、diff、preview 的状态关系。
- diff 展示边界。
- preview 刷新状态。
- iframe sandbox 的作用和限制。
- postMessage 的安全校验。
- 旧 preview ready / message 覆盖新状态的竞态问题。

## 2. File Change 模型

### 核心概念

file change 是 AI 对某个文件提出的变更建议。它不是简单一段文本，而是一个可被 UI 展示、选择、确认、预览和回滚的实体。

一个最小 file change 通常包含：

- `id`
- `path`
- `type`：added / modified / deleted
- `oldContent`
- `newContent`
- `status`：suggested / applied / rejected

### 为什么要建模

如果没有 file change 模型，前端只能展示一坨文本 diff，很难做到：

- 文件树选中。
- 单文件 diff 查看。
- 按文件 apply / reject。
- preview 根据变更刷新。
- 失败后定位哪个文件出问题。

### 面试说法

我会把 AI 生成的文件变更建成独立实体，而不是只存一段 diff 字符串。这样文件树、diff 视图、确认应用和 preview 都能围绕同一个 file change 状态工作。

## 3. 文件树、Diff、Preview 的关系

### 三者职责

文件树：

- 展示有哪些文件发生变化。
- 提供选择入口。
- 显示每个文件的变更类型和处理状态。

Diff：

- 展示当前选中文件的 old / new 内容。
- 帮用户判断 AI 建议是否合理。
- 提供 apply / reject 入口。

Preview：

- 展示应用变更后的运行或渲染结果。
- 告诉用户当前预览是 idle / starting / ready / refreshing / error。
- 帮助发现 UI 或运行时问题。

### 状态流

一个典型流程：

1. AI 生成 file changes。
2. 文件树展示变更列表。
3. 用户选中文件。
4. Diff 展示 selected file。
5. 用户 apply 或 reject。
6. 如果影响 preview，preview 进入 refreshing。
7. preview ready 后展示最新结果。
8. preview error 时展示错误和恢复路径。

### 常见误区

- 文件树选中态、diff 内容、preview 状态各自乱存，最后状态不同步。
- apply 后只改文件状态，不处理 preview 刷新。
- preview ready 后没有校验当前版本，旧 ready 覆盖新 preview。
- deleted 文件仍尝试展示 newContent。

## 4. Diff 展示边界

### Diff 要回答什么

一个好的 diff 视图至少回答：

- 改了哪个文件。
- 是新增、修改还是删除。
- 旧内容是什么。
- 新内容是什么。
- 当前建议状态是什么。
- 用户可以 apply 还是 reject。

### 大 diff 风险

大 diff 可能带来：

- 渲染卡顿。
- 页面滚动困难。
- 用户难以定位重点。
- 一次性 apply 风险变大。

基础处理方式：

- 默认只展示选中文件。
- 大文件做折叠或截断。
- 按文件确认。
- 高风险文件标出 summary。

### 面试说法

diff 视图不是只把文本塞到页面里。它要和文件状态、用户确认、preview 刷新联动。大 diff 还要考虑性能和可读性，不能一次性把所有内容全量展开。

## 5. Preview 状态

### PreviewState

一个最小 preview 状态可以是：

- `idle`：还没开始。
- `starting`：正在启动。
- `ready`：可访问。
- `refreshing`：变更后正在刷新。
- `error`：启动或刷新失败。

### 为什么需要独立状态

preview 不是 run 状态的简单复制。

run 可能已经 done，但 preview 还在 starting；某个文件 apply 后，run 不一定重跑，但 preview 可能 refreshing；preview 失败也不一定代表整个 AI run failed。

### 面试说法

我会把 preview 状态独立建模。它和 run、file change 有关系，但不能混成一个状态。这样才能表达“AI 分析完成了，但预览还在刷新”或者“预览失败，但 review 结果仍可查看”。

## 6. iframe Preview

### iframe 解决什么

iframe 可以把 preview 页面和主应用隔离开：

- 样式隔离。
- JS 运行上下文隔离。
- 避免 preview 页面直接污染主应用 DOM。
- 方便刷新和重载。

### iframe 不能自动解决什么

iframe 不是天然安全边界。

还需要考虑：

- 是否加 `sandbox`。
- 允许哪些能力。
- preview URL 是否可信。
- iframe 是否能跳转顶层页面。
- 是否能访问父页面。
- 与父页面通信是否校验。

### sandbox 常见策略

根据需要最小授权：

- 默认加 `sandbox`。
- 谨慎使用 `allow-scripts`。
- 谨慎使用 `allow-same-origin`。
- 不随便给 `allow-top-navigation`。
- 不给不必要的表单、弹窗、下载能力。

## 7. postMessage 安全

### postMessage 解决什么

preview iframe 可能需要告诉主应用：

- preview ready。
- preview error。
- 当前路由变化。
- 控制台错误。
- 截图或尺寸信息。

这类跨窗口通信通常用 `postMessage`。

### 必须校验什么

接收 message 时至少校验：

- `origin`：消息来自允许的域。
- `source`：消息来自当前 iframe 的 `contentWindow`。
- `type`：只处理白名单消息类型。
- `payload`：字段结构和取值合法。
- `previewId` / `version`：只接受当前 preview 的消息。

### 不要这样做

```ts
window.addEventListener('message', (event) => {
  setPreviewState(event.data)
})
```

问题：

- 没校验来源。
- 没校验消息类型。
- 没校验字段结构。
- 任何页面都可能伪造消息。

### 面试说法

iframe preview 的 postMessage 必须做白名单校验。我会校验 origin、source、message type 和 payload，最好再带 previewId 或 version，避免旧 iframe 的 ready 消息覆盖当前 preview 状态。

## 8. 竞态问题

### 常见竞态

- 用户快速切换文件，旧 preview 返回 ready。
- apply A 后 preview refreshing，随后 apply B，A 的 ready 覆盖 B。
- iframe reload 后旧 iframe 仍发 message。
- run 重试后旧 run 的 preview 消息还在写状态。

### 防护方式

- 每次 preview refresh 带 `previewId` 或 `version`。
- message 回来时校验当前 active preview。
- iframe 卸载时移除 listener。
- runId / fileChangeId / previewId 一起校验。
- error 和 ready 都要走同一套版本校验。

## 9. 系统设计口径

如果被问“文件变更、diff、preview 如何联动”，可以按这个顺序答：

1. 先建模：`FileChange`、`SelectedFileId`、`PreviewState`。
2. 文件树展示 file changes，并管理选中文件。
3. Diff 只展示 selected file，提供 apply / reject。
4. apply 后更新 file change status，并触发 preview refreshing。
5. preview iframe 通过 postMessage 回传 ready / error。
6. 接收 message 时校验 origin、source、type、payload 和 preview version。
7. 用版本号防止旧 preview 消息覆盖新状态。

## 10. 常见误区

- 把 diff 当字符串，不建 file change 实体。
- 把 preview 状态塞进 run.status。
- iframe 加了就以为安全。
- postMessage 只看 `type`，不看 origin/source。
- 没有 preview version，导致旧 ready 覆盖新状态。
- 大 diff 全量展开，造成渲染卡顿。
- apply 后不刷新 preview，用户不知道结果是否生效。

## 11. 60 秒回答模板

我会把文件变更建成 `FileChange` 实体，而不是只存一段 diff 字符串。文件树负责展示变更列表和选中文件，diff 负责展示当前文件的 old/new 内容并提供 apply/reject，preview 独立维护 starting、ready、refreshing、error 等状态。

当用户 apply 某个文件后，我会更新 file change 状态，并触发 preview refresh。preview 通常放在 iframe 里隔离运行环境，但 iframe 不是天然安全边界，所以需要 sandbox，并且 postMessage 要校验 origin、source、message type、payload，最好带 previewId 或 version，防止旧 iframe 的 ready/error 消息覆盖当前状态。

## 12. 自测题

1. 为什么不能只把 AI 生成的 diff 当成字符串？
2. `FileChange` 至少需要哪些字段？
3. 文件树、diff、preview 分别负责什么？
4. 为什么 preview 状态不应该直接塞进 run.status？
5. iframe sandbox 解决什么，不能解决什么？
6. postMessage 至少要校验哪些内容？
7. 为什么需要 previewId / version？
8. apply 文件后 preview 应该如何变化？
9. 大 diff 有哪些性能和体验风险？
