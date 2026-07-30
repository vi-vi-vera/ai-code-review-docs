# 第 4 周复盘：Tool Timeline 与 AI 产品 UX

## 本周结论

第 4 周不是失败周。

本周有明确 Demo 增量：Tool Timeline 展开/折叠 + 状态文案，以及 Diff Preview 的 confirm apply / reject mock。

这一周从“AI 正在做什么”推进到“用户是否接受 AI 建议”，完成了 AI 产品 UX 的过程透明和用户掌控感闭环。

## 本周 Demo 增量

- Tool Timeline item 支持展开/折叠。
- Tool Timeline 默认展示工具名、状态文案、摘要和下一步。
- 展开后展示 input / output / details。
- `failed` 和 `skipped` 状态文案语义区分：失败是系统没做成，跳过是流程没有执行。
- Diff Preview 支持选择文件建议。
- `Confirm apply` 会先弹出确认框，再把文件状态改成 `applied`。
- `Reject` 会把文件状态改成 `rejected`。
- 文件建议状态支持 `suggested / applied / rejected`。

## 本周面试证据

- `A-todos/knowledge-points/04-tool-timeline-ai-product-ux.md`
- `A-todos/interview-cards/14-tool-timeline-ai-product-ux.md`
- `A-todos/ai-code-review-workbench/src/components/ToolTimeline.tsx`
- `A-todos/ai-code-review-workbench/src/components/DiffPreview.tsx`
- `A-todos/ai-code-review-workbench/src/types.ts`
- `A-todos/ai-code-review-workbench/src/mockData.ts`
- `A-todos/learning-progress.md`

## 是否跑偏

没有。

- 没有开第二项目。
- 没有扩成完整权限系统。
- 没有做真实文件写入。
- 没有把 apply 扩成完整后端流程。
- UI 没继续过度打磨，只保留第 4 周需要的交互闭环。

## 第 4 周验收

- Tool Timeline 能解释 AI 正在做什么：通过。
- 每个 tool 有状态文案和摘要：通过。
- failed / skipped 能区分：通过。
- 用户能查看工具细节：通过。
- 用户能确认应用或拒绝 AI 建议：通过。
- 高风险动作有确认弹窗：通过。
- 面试卡沉淀：通过。

## 仍有缺口

- `Confirm apply` 仍是 mock 状态更新，不是真实文件写入。
- Undo / rollback 只完成口述设计，没有做 Demo 实作。
- 真实产品还需要 apply 中间态、失败回滚、审计字段和冲突处理。
- 第 5 周不要继续扩第 4 周 UI，应进入 Prompt / tool calling / structured output 主线。

## 第 5 周第一件事

进入第 5 周前，先生成纯知识文档：

`A-todos/knowledge-points/05-prompt-tool-calling-structured-output.md`

第 5 周第一步要先理解：

- prompt 输入约束。
- tool calling 的 schema。
- structured output 的前端解析边界。
- golden cases 如何验证输出稳定性。

验收优先级：

- 先补纯知识文档。
- 再做 Demo 中的 review schema / mock structured output。
- 最后沉淀结构化输出面试卡。
