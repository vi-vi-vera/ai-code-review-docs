# Diff / Preview State Sync

## 可能问法

- 文件树、diff、preview 如何联动？
- 为什么不能只把 AI 生成的 diff 当成字符串？
- preview 状态为什么不能塞进 `run.status`？
- apply 后 preview 应该怎么刷新？
- 怎么防止旧 preview ready 覆盖新状态？
- iframe preview 和 postMessage 要注意什么？

## 60 秒回答骨架

我会先把文件变更建成 `FileChange` 实体，而不是只存一段 diff 字符串。它至少包含 `id / path / type / oldContent / newContent / status`，这样文件树、diff、apply/reject 和 preview 都能围绕同一个实体联动。

文件树负责展示变更列表和选中文件，diff 只展示当前 selected file 的 old/new 内容，preview 独立维护自己的状态，比如 `idle / starting / ready / refreshing / error`。preview 不能直接塞进 `run.status`，因为 run 表示 AI 任务状态，而 preview 表示产物预览状态，两者生命周期不一样。

当用户 apply 某个文件后，我会更新 file change 状态，并触发 preview refresh。preview 刷新时带 `previewId` 或 `version`，ready/error 回来时校验当前版本，避免旧 iframe 或旧请求把新 preview 状态覆盖掉。

## 60 秒口述版

我会先把文件变更建成 `FileChange` 实体，用它记录文件路径、变更类型、old/new 内容和当前状态，而不是只存一段 diff 字符串。文件树负责展示所有有改动的文件列表，并维护当前 selected file；用户选中某个文件后，diff 区展示这个文件的具体 old/new 变化。

preview 用来展示当前产物的预览效果，它有独立的 `PreviewState`，不直接塞进 `run.status`。因为 run 表示 AI 任务状态，preview 表示产物预览状态，run done 时 preview 可能还在 starting，用户 apply 文件后 run 不一定重跑，但 preview 可能需要 refresh。

当用户 apply 某个文件且影响预览时，会触发 preview 从 `refreshing` 进入 `ready` 或 `error`。如果 preview 用 iframe，它会通过 postMessage 向主应用传递状态。主应用不能直接信任消息，需要校验 `origin / source / type / payload`，并且校验 `previewId` 或 `version`。这样旧 preview 发来的 ready/error 消息，即使晚到，也会因为版本不一致被丢弃，避免污染当前状态。

## 3 分钟深挖

AI Code Review 工作台里，文件变更不是纯文本。用户需要按文件查看、按文件确认、拒绝某个建议、预览某个变更影响，后续还可能做回滚或冲突处理。所以我会把 file change 当成产品实体建模，而不是把模型输出的一段 diff 直接塞到页面。

文件树、diff、preview 的职责要拆开。文件树解决“有哪些文件变了”和“当前选中哪个文件”；diff 解决“这个文件具体改了什么”；preview 解决“应用变更后运行或渲染结果是什么”。这三个状态有关联，但不能混成一个大状态。

preview 尤其需要独立建模。比如 AI run 已经 done，但 preview 可能还在 starting；用户 apply 某个文件后，run 不一定重新执行，但 preview 可能要 refreshing；preview error 也不一定代表整个 run failed。如果把 preview 塞进 run.status，会导致状态语义变混乱。

竞态风险主要出现在异步刷新。用户可能连续 apply 两个文件，或者 iframe reload 后旧 iframe 还在发 ready message。如果不带 preview version，旧 ready 可能覆盖新 preview。所以刷新时要生成新的 `previewId/version`，回调或 message 回来时必须校验当前 active preview。

如果 preview 用 iframe，还要注意安全边界。iframe 可以隔离样式和 JS 上下文，但不是完整安全方案。实际接 postMessage 时，要校验 `origin / source / type / payload / previewId`，只处理白名单消息。

## 当前 Demo 版本

当前 Demo 已做：

- `FileChange` 作为文件变更实体。
- 文件列表可选择不同文件。
- Diff 展示 selected file 的 old/new 内容。
- 新增 `ActivePreview`：
  - `status`
  - `fileId`
  - `previewId`
  - `version`
- 选中文件时 preview 跟随当前文件。
- apply 后 preview 进入 `refreshing`，再 mock 回到 `ready`。
- mock iframe 使用 `sandbox=""`。
- iframe `srcDoc` 中的文件内容先做 HTML escape。
- preview note 说明真实 postMessage 要校验 origin、source、type、payload、version。
- 新增 `validatePreviewMessage` 纯函数，校验 origin、source、message shape 和 active previewId。
- 新增 `previewMessage.test.ts`，覆盖合法消息、非法 origin/source、非法结构、旧 previewId。

当前仍是 mock preview，不是真实运行产物，也没有真实 postMessage listener。它证明的是状态模型和安全边界，而不是完整 preview 平台。

## 追问与应对

追问：为什么不直接把 diff 字符串展示出来？

回答：展示字符串只能解决“看见改动”，但解决不了选中文件、按文件确认、preview 刷新、回滚和排查。建成 `FileChange` 后，UI 和状态流才有稳定实体。

追问：preview 为什么不属于 run.status？

回答：run 是 AI 任务生命周期，preview 是产物预览生命周期。run done 时 preview 可能还没 ready；preview error 也不一定代表 run failed。混在一起会导致状态语义不清。

追问：apply 后 preview 怎么处理？

回答：先更新文件状态，再触发 preview refreshing。刷新生成新的 `previewId/version`，ready 或 error 回来时校验版本，只接受当前 preview 的结果。

追问：旧 iframe 消息怎么防？

回答：postMessage 不只看 type，还要校验 origin、source、payload 和 previewId/version。旧 iframe 即使发 ready，也会因为版本不匹配被丢弃。

追问：iframe 加 sandbox 就安全了吗？

回答：不是。sandbox 只是限制 iframe 能力，仍然要控制允许的权限，并校验 postMessage。不能因为用了 iframe 就信任它发来的消息。

## 不该怎么答

- 不要说 diff 就是一段字符串。
- 不要把 preview 状态塞进 run.status。
- 不要说 iframe 天然安全。
- 不要只校验 postMessage 的 `type`。
- 不要忽略旧 preview ready 覆盖新状态。
- 不要把当前 mock preview 说成真实运行环境。

## 自测题

1. `FileChange` 至少包含哪些字段？
2. 文件树、diff、preview 各自负责什么？
3. 为什么 preview 状态要独立建模？
4. apply 后 preview 状态应该怎么变化？
5. `previewId/version` 解决什么竞态？
6. iframe sandbox 解决什么，不能解决什么？
7. postMessage 至少要校验哪些字段？
8. 当前 Demo 做到了什么，没做到什么？

## 本卡新增作品集证据

- `A-todos/knowledge-points/07-file-diff-preview-postmessage.md`
- `A-todos/ai-code-review-workbench/src/types.ts`
- `A-todos/ai-code-review-workbench/src/components/DiffPreview.tsx`
- `A-todos/ai-code-review-workbench/src/previewMessage.ts`
- `A-todos/ai-code-review-workbench/src/previewMessage.test.ts`
- `A-todos/ai-code-review-workbench/src/App.css`
