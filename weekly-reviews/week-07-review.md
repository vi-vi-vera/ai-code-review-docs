# 第 7 周复盘：File Diff 与 Preview

## 本周结论

第 7 周不是失败周。

本周有明确 Demo 增量：文件列表、diff、mock preview 三者联动；apply 后 preview refresh；postMessage message shape / validator 与单测。

这一周的核心收获是：AI 生成的文件变更不能只当字符串展示，而要建成 `FileChange` 实体；preview 要独立于 run 状态；iframe / postMessage 通信必须校验来源、结构和 preview 版本，避免旧消息污染当前状态。

## 本周 Demo 增量

- Diff Preview 内新增 mock preview panel。
- 新增 `ActivePreview` 状态：
  - `status`
  - `fileId`
  - `previewId`
  - `version`
- 选中文件时，diff 和 preview 跟随 selected file 切换。
- apply 文件后，preview 从 `refreshing` mock 到 `ready`。
- mock iframe 使用 `sandbox=""`。
- iframe `srcDoc` 中的文件内容做 HTML escape。
- 新增 `previewMessage.ts`：
  - `PreviewMessage`
  - `validatePreviewMessage`
- 新增 `previewMessage.test.ts`，覆盖 valid message、invalid origin、invalid source、invalid shape、stale preview id。

## 本周面试证据

- `A-todos/knowledge-points/07-file-diff-preview-postmessage.md`
- `A-todos/interview-cards/17-diff-preview-state-sync.md`
- `A-todos/demo-design-notes/03-diff-preview-state-sync.md`
- `A-todos/learning-progress.md` 第 7 周记录
- `A-todos/ai-code-review-workbench/src/components/DiffPreview.tsx`
- `A-todos/ai-code-review-workbench/src/previewMessage.ts`
- `A-todos/ai-code-review-workbench/src/previewMessage.test.ts`
- `A-todos/ai-code-review-workbench/src/types.ts`

## 是否跑偏

没有。

- 没有开第二个作品集项目。
- 没有扩成完整在线 IDE。
- 没有做真实文件系统。
- 没有做完整 sandbox 平台。
- 没有做复杂 HMR / live reload。
- 没有把 mock preview 说成真实运行环境。

## 第 7 周验收

- 文件树可选中：通过。
- diff 可展示：通过。
- preview 状态可变更：通过。
- apply 后 preview refresh：通过。
- postMessage message shape / validator：通过。
- validator 单测：通过。
- diff/preview 系统设计笔记：通过。
- 60 秒口述：通过，但需要记住补齐 `PreviewState` 独立状态和 `origin / source / type / payload` 校验。

## 仍有缺口

- preview 仍是 mock，不是真实运行产物。
- 还没有接真实 postMessage listener。
- iframe 只展示最小 sandbox / escape 边界。
- 没有真实 patch apply、rollback 或冲突处理。
- 大 diff 性能还没有专项处理。

## 第 8 周第一件事

进入第 8 周：测试与性能复盘。

按规则，先生成纯知识文档：

`A-todos/knowledge-points/08-testing-performance-review.md`

第 8 周第一步要先理解：

- mock SSE / stream / async state 如何测试。
- 状态机、stale response、cancel/retry/failed 如何测。
- 长消息、长日志、长 diff 的性能风险。
- React Profiler / Performance 面板如何做一次定位。
- 性能复盘应该记录指标、定位过程、改动和结果。

验收优先级：

- 先补第 8 周纯知识文档。
- 再补 2-3 个关键测试。
- 再做一个很小的长消息或长日志性能优化。
- 最后沉淀性能复盘和测试面试卡。
