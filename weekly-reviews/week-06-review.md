# 第 6 周复盘：LLM 输出安全与确认机制

## 本周结论

第 6 周不是失败周。

本周有明确 Demo 增量：LLM output safety panel，以及 Diff Preview apply modal 的敏感操作确认信息。

这一周的核心收获是：LLM 输出要按不可信输入处理；前端 sanitize 负责渲染安全，确认 UI 负责用户决策，后端权限校验才是最终执行边界。

## 本周 Demo 增量

- 新增 `llmSafety.ts`，提供 malicious markdown mock 和最小 `sanitizeMarkdown`。
- 新增 `llmSafety.test.ts`，覆盖 script tag、事件属性、危险链接和 fixture。
- 新增 `LlmSafetyPanel`，展示 raw output、sanitized output、blocked items。
- Chat 面板接入 LLM safety panel。
- Diff Preview apply modal 增强确认文案。
- Apply 前展示：
  - File
  - Operation
  - Risk level
  - Rollback
  - Permission

## 本周面试证据

- `A-todos/knowledge-points/06-llm-output-safety-and-confirmation.md`
- `A-todos/interview-cards/16-llm-output-safety-and-confirmation.md`
- `A-todos/learning-progress.md` 第 6 周记录
- `A-todos/ai-code-review-workbench/src/llmSafety.ts`
- `A-todos/ai-code-review-workbench/src/llmSafety.test.ts`
- `A-todos/ai-code-review-workbench/src/components/LlmSafetyPanel.tsx`
- `A-todos/ai-code-review-workbench/src/components/ChatPanel.tsx`
- `A-todos/ai-code-review-workbench/src/components/DiffPreview.tsx`

## 是否跑偏

没有。

- 没有扩成完整权限平台。
- 没有扩成完整安全网关。
- 没有做真实文件 apply。
- 没有做完整 rollback 系统。
- 没有把后端权限校验混成前端职责。

## 第 6 周验收

- LLM 输出不可信输入：通过。
- Markdown / HTML sanitize 基础口述：通过。
- malicious markdown Demo：通过。
- sanitize mock 与单测：通过。
- 敏感操作确认检查清单：通过。
- apply modal 风险确认信息：通过。
- 60 秒口述：通过。

## 仍有缺口

- `sanitizeMarkdown` 是教学 mock，不是生产级 sanitizer。
- 当前只覆盖最小危险样例。
- 没有接入成熟 sanitize 库。
- apply modal 只是 mock 确认，不是真实权限或文件写入。
- rollback 目前是口述设计，没有真实 patch history。

## 第 7 周第一件事

进入第 7 周：File diff / iframe preview / postMessage。

按规则，先生成纯知识文档：

`A-todos/knowledge-points/07-file-diff-preview-postmessage.md`

第 7 周第一步要先理解：

- file diff 的展示边界。
- preview 与主应用的隔离关系。
- iframe sandbox 能解决什么，不能解决什么。
- postMessage 为什么要校验 origin、source、type 和 payload。
- AI Agent 工作台里 preview 状态如何和 run / tool / diff 联动。

验收优先级：

- 先补第 7 周纯知识文档。
- 再做 Demo 中 diff 与 preview 的最小联动。
- 最后沉淀 Diff Preview / postMessage 面试卡。
