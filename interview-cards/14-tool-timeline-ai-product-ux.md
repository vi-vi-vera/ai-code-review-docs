# Tool Timeline 与 AI 产品 UX

## 可能问法

- AI 产品为什么不能只显示一个 loading？
- Agent 工具调用过程前端怎么展示？
- Tool Timeline 应该展示哪些信息？
- `failed` 和 `skipped` 有什么区别？
- 如何让用户对 AI 自动化流程有掌控感？

## 60 秒回答骨架

AI 产品里的等待不是普通 loading。一次 Agent 任务可能包含理解需求、读取文件、调用工具、生成结果、预览或应用变更等多个步骤。如果只显示 spinner，用户不知道系统是在正常执行、等待工具、已经失败，还是卡住了。

我会用 Tool Timeline 把过程拆成可理解的步骤，每个步骤有明确状态，比如 `pending / running / success / failed / skipped`。默认展示步骤名、状态文案和结果摘要，展开后再看输入、输出、错误原因或日志。这属于渐进披露：先让用户知道发生了什么，需要时再看细节。

同时，AI 产品要给用户掌控感。生成中可以 stop，失败后可以 retry，高风险动作需要 confirm，建议结果可以 reject 或 undo。这样用户能理解 AI 做了什么，也能在关键节点接管。

## 60 秒口述版

AI 产品里的等待不是普通 loading。一次 Agent 任务可能包含读文件、调用工具、生成建议、预览和应用变更，如果只给用户一个 spinner，用户不知道系统到底是在正常执行、卡住了，还是已经失败。

所以我会用 Tool Timeline 把过程拆成步骤，每一步都有明确状态，比如 `pending / running / success / failed / skipped`。默认展示工具名、状态文案和摘要；需要排查时再展开 input、output、错误原因或日志。这里的关键是渐进披露，既要透明，也不能把页面变成日志墙。

另外我会区分 failed 和 skipped：failed 是做了但没做成，需要解释原因和恢复路径；skipped 是这一步没有执行，可能是用户取消或流程分支。对于高风险动作，比如 apply patch 或部署，AI 只能提出建议，真正执行前要让用户 confirm、reject 或后续 undo。

## 3 分钟深挖

Tool Timeline 的核心价值是把 AI 的黑盒过程变成用户能理解的过程。普通 loading 只能告诉用户“系统正在忙”，但 Agent 产品里，用户真正关心的是“现在忙在哪一步”“是不是正常等待”“失败发生在哪个工具”“我现在能不能取消或重试”。

状态文案要和状态语义对齐。`pending` 表示步骤已经排队但还没开始，文案应该表达等待前一步完成；`running` 表示正在执行，要告诉用户正在做什么；`success` 不只是绿色勾，最好给结果摘要；`failed` 表示系统尝试执行但失败，需要给原因和恢复路径；`skipped` 表示这一步没有执行，可能是用户取消或流程分支导致，不应该用错误语气。

`failed` 和 `skipped` 尤其不能混。failed 是系统没完成，用户需要知道原因和下一步，比如 retry 或查看日志。skipped 是流程没有走这一步，不一定是坏事。如果用户主动 stop 后把后续工具都标成 error，会让用户误以为系统出了问题。

展开/折叠是为了控制信息密度。默认状态下，用户只需要看到步骤名、状态和摘要；当某一步失败或用户想追查时，再展开 input、output、details 或 request id。这样既保留透明度，也不会把主界面变成日志面板。

掌控感是 AI 产品 UX 的关键。代码修改、部署、权限、数据删除这类高风险操作，不能让 AI 悄悄自动完成。前端需要提供 cancel、retry、confirm、reject、undo、inspect 等入口，让用户知道 AI 的动作边界，并能在关键节点做决定。

对于 AI 给出的代码建议，我不会把“生成建议”和“应用建议”混成一步。生成建议可以自动完成，但真正改文件前应该有确认入口；用户也应该能拒绝某条建议。这样 AI 负责提出方案，用户负责最终决策。

## failed vs skipped

| 状态 | 含义 | 文案重点 | 用户动作 |
|---|---|---|---|
| `failed` | 执行了，但失败 | 原因、影响、恢复路径 | retry、查看详情、修改输入 |
| `skipped` | 没有执行 | 为什么跳过、是否正常 | 继续观察或重新开始 |

一句话区分：

> failed 是“做了但没做成”；skipped 是“这一步没有做”。

## Tool 输入输出怎么展示

默认展示：

- 工具名称。
- 当前状态。
- 简短摘要。
- 下一步提示。

展开后展示：

- 关键 input。
- 关键 output。
- 错误原因。
- request id / trace id。
- 必要日志。

不应该默认展示：

- 大段原始 JSON。
- 敏感参数。
- token、cookie、内部密钥。
- 噪声日志。

## 状态文案原则

- 具体：不要只写 `Processing`，要写正在做什么。
- 可行动：失败时告诉用户可以 retry、查看详情或修改输入。
- 语义准确：cancel、failed、skipped 不混用。
- 信息分层：默认摘要，展开看细节。
- 语气克制：用户主动取消不要写成系统错误。

## Confirm / Reject 设计

### 为什么需要确认

AI 生成代码建议和应用代码建议是两件事。生成建议只是信息输出；应用建议会改变文件状态，属于更高风险动作。

需要确认的原因：

- AI 可能误判上下文。
- 代码修改可能影响运行结果。
- 用户需要知道将要应用哪一个文件变更。
- 真实产品里可能还要支持撤销、冲突处理和审计。

### Reject 的意义

Reject 不是失败态，而是用户主动拒绝 AI 建议。

它表示：

- 用户看过建议。
- 当前建议不被采纳。
- 后续流程不应该继续把这条建议当成待处理。

### 面试说法

我会把 AI 建议的生命周期拆清楚：`suggested` 表示 AI 给出建议，`applied` 表示用户确认后应用，`rejected` 表示用户拒绝。这能避免 AI 自动修改高风险内容，也让用户在每条建议上有明确决策权。

## Undo / Rollback 口述设计

### 为什么需要

确认 apply 只能降低误操作概率，不能保证 AI 建议一定正确。代码修改这类动作最好还要有撤销或回滚设计，避免用户确认后发现问题却无法恢复。

### 最小设计

我会把 apply 设计成可追踪动作，而不是只改一个 UI 状态：

- apply 前保留原始内容或 patch 反向补丁。
- apply 后记录 `appliedAt`、`appliedBy`、`runId`、`fileId`。
- UI 上提供短期 undo 入口。
- undo 时把文件状态从 `applied` 回到 `suggested` 或 `reverted`。
- 如果真实写文件失败，要把状态回滚，并展示失败原因。

### 状态口径

可以把文件建议状态扩展成：

```text
suggested -> applied -> reverted
suggested -> rejected
suggested -> applying -> apply_failed
```

当前 Demo 只做到 `suggested / applied / rejected`，没有实现真实文件写入和 undo。面试中要明确说这是 mock apply，真实产品会补 apply 中间态、失败回滚和撤销入口。

### 面试说法

我会把 apply 看成一个有副作用的动作，所以不会只在前端把状态改成 applied。真实产品里会先保存原始内容或反向 patch，apply 成功后记录审计信息；如果用户发现问题，可以 undo；如果 apply 失败，要回滚 UI 状态并展示失败原因。这样用户不只是能确认，还能从错误决策里恢复。

## 结合 Demo 的版本

当前 Demo 已做：

- `ToolCall` 增加 `summary / statusText / nextAction / details`。
- Tool Timeline item 支持展开/折叠。
- 默认展示 tool 名称、状态文案、摘要和下一步。
- 展开后展示 input / output / details。
- `failed` 使用失败语义和 retry 提示。
- `skipped` 使用跳过语义，不按错误处理。
- Diff Preview 支持选择文件建议。
- `Confirm apply` 会先弹出确认框，再把文件状态改成 `applied`。
- `Reject` 会把文件状态改成 `rejected`。
- `FileChange.status` 表达 `suggested / applied / rejected`，用于区分 AI 建议和用户决策。
- Undo / rollback 目前只做口述设计，没有在 Demo 中实现真实文件回滚。

这部分能作为第 4 周 Demo 增量：把 AI 执行过程从静态状态列表升级为可解释、可展开、带恢复路径的 Timeline，并把 AI 建议结果交回给用户确认或拒绝。

## 追问与应对

追问：为什么不用一个 loading 就够了？

回答：Agent 的执行过程可能包含多个阶段。loading 只能表示“忙”，不能解释当前步骤、失败位置和用户下一步。Tool Timeline 能把过程、状态和恢复路径展示出来。

追问：为什么要做展开/折叠？

回答：工具调用信息量很大，默认全展开会干扰主流程。展开/折叠是渐进披露，默认给摘要，需要排查时再看 input、output 和 details。

追问：failed 和 skipped 为什么要区分？

回答：failed 是系统尝试后失败，需要解释原因和恢复路径；skipped 是步骤没有执行，可能是用户取消或流程分支导致。如果混用，用户会误判问题严重性。

追问：Tool input/output 全部展示是否更透明？

回答：不一定。透明不等于把所有原始数据都堆出来。应该默认展示关键摘要，展开后看必要细节，同时注意敏感字段脱敏和日志噪声控制。

追问：用户掌控感具体靠什么实现？

回答：靠过程透明和操作入口。比如生成中可 cancel，失败后可 retry，高风险动作前 confirm，结果可 reject 或 undo，细节可 inspect。

追问：为什么 apply 要确认，但 reject 可以直接点？

回答：apply 会改变文件状态，风险更高，所以需要二次确认。reject 是用户放弃当前建议，通常不会产生不可逆副作用，可以直接执行。真实产品里如果 reject 会触发后续自动流程，也可以再加确认。

追问：AI 生成建议后为什么不自动 apply？

回答：代码修改属于高风险动作，AI 可能误判上下文。更稳妥的方式是 AI 负责生成建议和解释原因，用户查看 diff 后决定 apply 或 reject。

追问：如果用户 apply 后后悔了怎么办？

回答：真实产品里应该有 undo 或 rollback。apply 前保存原始内容或反向 patch，apply 后记录 run id、file id 和操作时间。用户撤销时用反向 patch 恢复，或者把状态标记为 reverted。当前 Demo 只做 mock 状态，不声称已经实现真实回滚。

追问：apply 失败后 UI 怎么处理？

回答：apply 应该有中间态，比如 applying。失败后不要把状态留在 applied，而要回到 suggested 或进入 apply_failed，并展示失败原因和 retry/rollback 入口。

## 不该怎么答

- 不要说“Tool Timeline 就是把日志展示出来”。
- 不要说“AI 产品 loading 久一点也没关系”。
- 不要把用户主动取消说成失败。
- 不要把所有工具输入输出默认展开。
- 不要只讲 UI 样式，不讲状态语义和恢复路径。
- 不要说高风险操作可以让 AI 自动完成后再通知用户。
- 不要把 `rejected` 说成系统失败；它是用户决策。
- 不要把生成建议和应用建议混成一个动作。
- 不要把 mock apply 说成真实写文件。
- 不要只做 apply，不考虑失败回滚和撤销。

## 自测题

1. Tool Timeline 解决的核心问题是什么？
2. 为什么 AI 产品不能只显示 spinner？
3. `pending` 和 `running` 的区别是什么？
4. `failed` 和 `skipped` 的区别是什么？
5. 展开/折叠为什么属于渐进披露？
6. 一个工具调用失败后，前端至少要展示哪些信息？
7. 哪些 AI 操作必须给用户确认或撤销入口？
8. 为什么 AI 代码建议不能默认自动 apply？
9. `suggested / applied / rejected` 分别表达什么用户流程？
10. apply 后如何设计 undo / rollback？
11. apply 失败时 UI 状态应该怎么收口？

## 本卡新增作品集证据

- `A-todos/ai-code-review-workbench/src/components/ToolTimeline.tsx`
- `A-todos/ai-code-review-workbench/src/components/DiffPreview.tsx`
- `A-todos/ai-code-review-workbench/src/types.ts`
- `A-todos/ai-code-review-workbench/src/mockData.ts`
- `A-todos/ai-code-review-workbench/src/App.css`
