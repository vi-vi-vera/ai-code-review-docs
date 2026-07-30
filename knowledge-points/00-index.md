# 知识点索引

## 覆盖范围

本目录沉淀第 1-3 周涉及的纯知识点，不绑定具体项目经历。

目标是补齐三类能力：

- 能理解概念。
- 能判断技术选型。
- 能在面试中讲出边界、风险和常见坑。

## 文档列表

| 文件 | 主题 | 主要解决的问题 |
|---|---|---|
| [01-react-ts-ui-basics.md](./01-react-ts-ui-basics.md) | React / TypeScript / UI 基础 | 复杂页面怎么拆、状态放哪里、Hook 和 Effect 怎么用、TS 怎么建模 |
| [02-state-machine-and-race-control.md](./02-state-machine-and-race-control.md) | 状态机与异步竞态 | 为什么用状态机、怎么处理 cancel/retry、怎么防旧响应覆盖新状态 |
| [03-streaming-protocols-and-abort.md](./03-streaming-protocols-and-abort.md) | 流式协议与中断 | SSE / WebSocket / fetch stream 怎么选、流式 Chat 如何建模、AbortController 解决什么 |
| [04-tool-timeline-ai-product-ux.md](./04-tool-timeline-ai-product-ux.md) | Tool Timeline 与 AI 产品 UX | AI 为什么不能只显示 loading、工具状态怎么定义、失败态和用户掌控感怎么设计 |
| [05-prompt-tool-calling-structured-output.md](./05-prompt-tool-calling-structured-output.md) | Prompt / Tool Calling / Structured Output | LLM 输出如何稳定被前端消费、tool schema 怎么设计、golden cases 怎么防退化 |
| [06-llm-output-safety-and-confirmation.md](./06-llm-output-safety-and-confirmation.md) | LLM 输出安全与确认机制 | LLM 输出为什么危险、sanitize 怎么做、tool 越权和敏感操作确认怎么设计 |
| [07-file-diff-preview-postmessage.md](./07-file-diff-preview-postmessage.md) | File Diff / Preview / postMessage | 文件变更、diff、preview 如何联动，iframe 和 postMessage 如何做安全边界 |
| [08-testing-performance-review.md](./08-testing-performance-review.md) | 测试与性能复盘 | AI 前端复杂状态如何测试，长消息/长日志/长 diff 如何定位和优化 |
| [09-minimal-sse-backend-and-modeling.md](./09-minimal-sse-backend-and-modeling.md) | 最小 SSE 后端与后端建模 | AI 应用全栈偏前端如何打通最小 SSE 后端闭环，实体、错误码、日志字段怎么设计 |
| [10-deployment-monitoring-debugging.md](./10-deployment-monitoring-debugging.md) | 部署、监控与排查 | 页面打不开、AI 一直转圈、SSE 断线如何分层排查，一键跑和日志指标怎么设计 |
| [11-system-design-and-project-story.md](./11-system-design-and-project-story.md) | 系统设计与项目故事 | 如何把 Demo 和真实项目经历讲成系统设计、trade-off 和项目故事 |
| [12-application-loop-and-mock-interview.md](./12-application-loop-and-mock-interview.md) | 投递闭环与模拟面试 | 如何把 Demo、面试卡、项目故事整理成可投递、可演示、可模拟面试的一套材料 |

## 三周知识主线

第 1 周解决“页面和数据怎么立起来”：

- 复杂页面拆分。
- React 状态分层。
- Hook / Effect 边界。
- TypeScript 实体建模。
- 基础 UI 组件能力。

第 2 周解决“状态如何不乱”：

- 显式状态机。
- 派生状态。
- cancel / retry / failed / done 的生命周期。
- stale response 防护。
- 纯函数状态转移与单测。

第 3 周解决“AI Chat 如何流式输出”：

- streaming message 建模。
- chunk append。
- stop generating。
- stream error。
- SSE / WebSocket / fetch stream 取舍。
- AbortController 与 runId 校验的关系。

第 4 周解决“AI 正在做什么如何让用户看懂”：

- Tool Timeline。
- pending / running / success / failed / skipped。
- 渐进披露。
- 等待感。
- 用户掌控感。
- 失败态文案。

第 5 周解决“LLM 输出如何稳定进入产品 UI”：

- prompt 约束。
- tool calling schema。
- structured output。
- partial JSON / 流式解析。
- golden cases。
- RAG / eval 口述边界。

第 6 周解决“LLM 输出和 AI 动作如何安全落地”：

- LLM 输出不可信。
- Markdown / HTML sanitize。
- XSS。
- prompt injection。
- tool calling 越权。
- 敏感操作确认。
- iframe / postMessage 安全。

第 7 周解决“文件变更如何进入 diff 和 preview 闭环”：

- file change 模型。
- 文件树选中态。
- diff 展示边界。
- preview 状态。
- iframe sandbox。
- postMessage origin/source/type/payload 校验。
- preview version 防旧消息覆盖。

第 8 周解决“复杂交互如何测试和优化”：

- mock stream / SSE 测试。
- 状态机单测。
- stale response / cancel / retry / failed 测试。
- 长消息、长日志、长 diff 性能风险。
- React Profiler / Performance 定位。
- 性能复盘写法。

第 9 周解决“AI 应用后端最小闭环如何讲清楚”：

- 最小 SSE handler。
- user / project / run / message / tool_call / file_change。
- run id / request id。
- 后端 run 状态机。
- cancel / timeout / disconnect。
- 错误码。
- 日志字段。
- Redis 使用场景口述。

第 10 周解决“Demo 跑起来以后如何排查问题”：

- 一键本地跑。
- dev / build / preview 区别。
- 页面打不开排查。
- AI 一直转圈排查。
- SSE 断线排查。
- Nginx buffering。
- sourcemap / env / CORS。
- logs / metrics / trace。
- P95 / P99。
- timeout / cancel / idempotency。
- Redis 使用场景口述。

第 11 周解决“如何把能力讲成系统设计和项目故事”：

- 前端系统设计答题框架。
- AI Code Review Workbench 5 分钟系统设计。
- Chat / Tool Timeline / Diff / Preview 串联。
- Run / Message / ToolCall / FileChange / PreviewState。
- trade-off 表达。
- 项目故事 1 分钟 / 3 分钟结构。
- QPilot / guild_web / guild_mp 真实边界表达。

第 12 周解决“如何把材料转成投递和面试闭环”：

- 5 分钟 Demo 演示脚本。
- 面试卡包分层。
- JD 筛选。
- 英文自我介绍和 QPilot 项目稿。
- 综合模拟面试。
- Demo / 项目 / 技术边界表达。

## 复习顺序

1. 先读 `01`，确认能说清组件边界和状态放置。
2. 再读 `02`，确认能画出状态机并解释旧响应污染。
3. 再读 `03`，确认能解释流式输出、中断和协议选型。
4. 再读 `04`，确认能解释 Tool Timeline、状态文案和用户掌控感。
5. 再读 `05`，确认能解释结构化输出、tool schema 和 golden cases。
6. 读 `06`，确认能解释 sanitize、prompt injection、敏感操作确认和 postMessage 校验。
7. 读 `07`，确认能解释 file change、diff、preview、iframe 和 postMessage。
8. 读 `08`，确认能解释测试分层、mock stream、Profiler 和性能复盘。
9. 读 `09`，确认能解释最小 SSE 后端、实体模型、错误码和日志字段。
10. 读 `10`，确认能解释页面打不开、AI 转圈、SSE 断线的排查路径。
11. 最后读 `11`，确认能用系统设计框架讲完整 Demo，并能讲 1 分钟项目故事。
12. 读 `12`，确认能用 Demo、面试卡和项目故事进入投递闭环。

## 最小自测

- 为什么复杂页面拆分不能只按视觉区域拆？
- 为什么 `canRetry` 这类值不应该单独存一份 state？
- 为什么多个 boolean 不适合表达互斥状态？
- 为什么 AbortController 不能替代 runId / requestId 校验？
- SSE、WebSocket、fetch stream 各自适合什么场景？
- Tool Timeline 解决的核心问题是什么？
- `failed` 和 `skipped` 的文案应该有什么区别？
- 为什么不能每个 stream chunk 都直接 `JSON.parse`？
- Golden cases 解决什么问题？
- 为什么 LLM 输出不能直接渲染为 HTML？
- 敏感操作确认和后端权限校验是什么关系？
- 为什么 preview 状态不应该直接塞进 run.status？
- postMessage 为什么要校验 origin、source、type 和 payload？
- AI Chat 流式输出最应该测哪些场景？
- 性能复盘至少应该包含哪些部分？
- run id 和 request id 有什么区别？
- 最小 SSE handler 要做哪些事？
- AI 一直转圈你会怎么查？
- SSE 断线为什么要关注 Nginx buffering？
- logs、metrics、trace 分别解决什么问题？
- 前端系统设计题为什么不能一上来讲组件？
- 设计 AI Code Review 工作台时，Run 为什么是中心实体？
- 项目故事 1 分钟应该包含哪 6 句话？
- 5 分钟 Demo 演示为什么不能逐个解释 UI？
- 第 12 周最低可投递版本包含哪些材料？
