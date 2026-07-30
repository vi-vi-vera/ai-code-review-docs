# 第 12 周综合模拟面试记录

## 模拟目标

这轮模拟面试用于检查是否已经具备“开始投递”的最低材料闭环。

覆盖范围：

- 5 分钟 Demo 演示。
- AI Code Review Workbench 系统设计。
- QPilot / guild_web / guild_mp 项目故事。
- 流式协议与状态一致性。
- LLM 输出安全与敏感操作确认。
- 生产排查。
- 英文自我介绍与英文 QPilot。

结论：

> 当前已经达到“中文投递可用”的最低线。英文部分达到开场和 QPilot 项目介绍可用线，但还需要继续练流畅度。综合模拟面试可以进入下一轮真人追问式练习。

## 总体评分

| 模块 | 评分 | 结论 |
|---|---:|---|
| Demo 5 分钟演示 | 8.5/10 | 通过 |
| 系统设计 | 8.5/10 | 通过 |
| QPilot 项目故事 | 8.5/10 | 通过 |
| guild_web 项目故事 | 8/10 | 通过 |
| guild_mp 项目故事 | 8/10 | 通过 |
| 生产排查 | 8/10 | 通过 |
| 英文自我介绍 | 8.5/10 | 通过 |
| 英文 QPilot | 8.5/10 | 通过 |
| 综合抗追问能力 | 7/10 | 需要继续练 |

## Q1. 请用 5 分钟介绍你的 Demo

考察点：

- 能否快速定位 Demo。
- 能否讲清核心流程。
- 能否覆盖状态、协议、安全、排查。
- 能否诚实表达生产边界。

通过答案要点：

- AI Code Review Workbench，不是完整 IDE。
- 用户提交 review 后创建 run。
- SSE 推送 `run_created / tool_status / message_delta / done / error`。
- Chat、Tool Timeline、Diff Preview 按 run id 更新。
- `Run` 是中心实体，`PreviewState` 独立。
- SSE parser 处理 frame，不直接 parse network chunk。
- LLM 输出 sanitize，敏感操作 confirm，后端权限校验。
- README 有 health check、SSE curl、排查 checklist。
- 当前是最小 Node backend + 内存 Map，生产补数据库、权限、event buffer、sandbox、监控。

结果：

- 通过。
- 通过版见 `A-todos/demo-design-notes/07-five-minute-demo-script.md`。

风险：

- 真实演示时容易因为操作页面而打断口述节奏。
- 需要记住不要逐个解释 UI。

## Q2. 设计一个 AI Agent 工作台

考察点：

- 是否从目标和非目标开始。
- 是否能拆数据模型、状态、协议、安全、性能、排查。

通过答案要点：

- 先定义为 AI Agent 类工作台。
- 目标是流式输出、工具过程可见、文件变更可确认、状态能收口、问题能排查。
- 非目标是完整 IDE、真实模型训练、完整后端平台、完整权限系统。
- `Run / Message / ToolCall / FileChange / ReviewFinding / PreviewState`。
- run status 和 message status 显式建模。
- SSE 适合当前单向推送，WebSocket 适合高频双向协作。
- 安全、性能、测试、排查都要覆盖。

结果：

- 通过。
- 通过版见 `A-todos/interview-cards/21-ai-code-review-workbench-system-design.md`。

风险：

- 5 道系统设计题目前还是提纲，没有逐题做完整追问。

## Q3. QPilot 你具体负责什么？

考察点：

- 是否能讲真实项目。
- 是否守住个人职责边界。
- 是否能自然连接 Demo。

通过答案要点：

- QPilot Code Agent 是企业级 AI 编程工作台。
- 复杂点不是 Chat，而是一次 Agent run 牵动消息流、tool call、文件变化、预览、部署状态。
- 个人参与前端 Agent 体验和交付链路相关模块：Git panel、deploy panel、preview flows、Skills、build-preview、logging/trace debugging。
- 不说自己 owner 整个平台。
- Demo 是对真实 Agent 前端问题的抽象。

结果：

- 中文 QPilot 90 秒：通过。
- 英文 QPilot 2 分钟：通过。
- 通过版见 `A-todos/interview-cards/22-project-stories-qpilot-guild.md` 和 `A-todos/interview-cards/25-english-qpilot-project-story.md`。

风险：

- 仍缺真实指标、CR、issue 或事故复盘链接。

## Q4. guild_web 的工程复杂度是什么？

考察点：

- 是否能用非 AI 项目证明大型前端工程能力。

通过答案要点：

- guild_web 是腾讯频道 Web 平台前端总仓。
- 多应用、多宿主、多公共包一起演进。
- 问题包括依赖不一致、组件重复、宿主能力散落、构建产物变大、线上问题不好排查。
- pnpm workspaces 管依赖，lerna independent 管发布。
- packages 沉淀公共能力，adapter/composable 隔离宿主差异。
- Nuxt SSR/CSR + manualChunks。
- Aegis / Datong / OpenTelemetry 做观测。

结果：

- 通过。

风险：

- 不要把所有工程治理说成个人从零主导。

## Q5. guild_mp 怎么守住主包 2M？

考察点：

- 是否能讲移动端/小程序工程约束。

通过答案要点：

- guild_mp 是 QQ 频道微信小程序端。
- 最大约束是微信小程序主包 2M 红线。
- 主包只保留核心 tab 和基础壳子。
- 业务按域拆到 16 个分包。
- protobuf 编解码和 worker 重能力放 pkg-pb / pkg-worker。
- 高频路径用 preloadRule。
- 参与 Feed 预数据、邮箱登录、AI 应用卡链接分发、CR 修复和监控埋点。

结果：

- 通过。

风险：

- 不要编造主包体积、白屏时长、命中率等指标。

## Q6. cancel/retry 后怎么防旧响应覆盖新 UI？

考察点：

- 状态机。
- stale response 防护。
- AbortController 和 runId 的职责区别。

通过答案要点：

- retry 创建新 run id。
- SSE event / chunk 都带 run id。
- 前端消费前校验是否等于 active run。
- cancel 后 run 进入 `cancelled`，done/failed/cancelled 是终态。
- AbortController 负责中断请求，但不能替代 runId 校验。
- runId 防止旧事件晚到后污染新 UI。

结果：

- 通过。

风险：

- 面试官可能追问“如果服务端 done 晚到怎么办”，回答：按 run id 和终态规则丢弃。

## Q7. 为什么 LLM 输出不能直接渲染？

考察点：

- LLM 输出安全。
- 前端确认和后端权限边界。

通过答案要点：

- LLM 输出本质是外部输入。
- 可能包含恶意 HTML、危险链接、伪造按钮或提示。
- 渲染前做 sanitize，过滤危险标签、事件属性、`javascript:` 链接等。
- apply patch、写文件、运行命令属于敏感操作，需要用户 confirm。
- 前端 confirm 不等于权限控制，真正权限由后端校验。

结果：

- 通过。

风险：

- 不要把教学 mock sanitize 说成生产级安全库。

## Q8. AI 一直转圈你怎么查？

考察点：

- 排查分层。
- requestId/runId。
- SSE / 代理 / 后端状态。

通过答案要点：

- 先看前端 run/message 状态：running/tooling/streaming。
- 看 Network 里 `/api/chat` 是否建立。
- 看 SSE 是否收到 `run_created / message_delta / done / error`。
- 用 requestId 查请求链路，用 runId 查 AI 任务生命周期。
- 查后端 run 是否卡在 tool/model、timeout、client disconnect。
- 看代理是否 buffering，SSE header 是否是 `text/event-stream`。
- 根据状态进入 failed/cancelled/retry。

结果：

- 通过。

风险：

- 真实生产中还需要 metrics/trace dashboard，目前 Demo 只做到本地排查手册。

## Q9. Please introduce yourself in English

考察点：

- 英文开场是否自然。
- 是否能讲方向、Demo、项目。

通过答案：

> Hi, I’m a frontend engineer focusing on AI product frontend and complex web applications. I mainly work with React, TypeScript, state modeling, streaming UI, and frontend engineering.
>
> Recently, I built an AI Code Review Workbench as a portfolio demo. It shows a run-based AI workflow with streaming chat, tool timeline, structured findings, file diff and preview, as well as cancel, retry, and troubleshooting support.
>
> I also have related project experience in AI agent tooling and large-scale frontend engineering, including QPilot Code Agent, guild_web, and guild_mp.

结果：

- 通过。

风险：

- 继续练自然语速，不要像背句子。

## Q10. Can you talk about QPilot in English?

考察点：

- 英文项目故事。
- owner 边界。

通过答案要点：

- QPilot is an enterprise AI coding workspace.
- The challenge is not just chat UI.
- One agent run involves streaming messages, tool calls, file changes, preview, Git, deployment, debugging.
- Work focused on frontend agent experience and delivery-related modules.
- Do not claim ownership of the whole platform.
- Lesson: AI agent frontend needs explicit state modeling.
- Demo abstracts this experience into a focused project.

结果：

- 通过。
- 通过版见 `A-todos/interview-cards/25-english-qpilot-project-story.md`。

风险：

- “I would not describe myself as the owner...” 这句要练到自然。

## 综合结论

当前可以开始投递的材料：

- 5 分钟 Demo 演示脚本。
- Demo 系统设计卡。
- 项目故事库。
- 面试卡包索引。
- JD 筛选模板 v2。
- 英文自我介绍。
- 英文 QPilot 项目稿。

当前仍需补：

- 第 12 周复盘。
- 如果开始真实投递，需要按 JD 生成实际投递记录。
- 如果有时间，逐题练 5 道系统设计题完整口述。

## 下一轮模拟建议

下一轮不要再问“请介绍 Demo”这种顺序题，而要改成压力追问：

- 你这个 Demo 和真实生产系统差在哪里？
- 如果 SSE 中途断线，用户刷新后怎么恢复？
- 如果两个 run 并发，状态怎么隔离？
- 如果 LLM 输出一个危险 patch，前端和后端分别做什么？
- QPilot 里哪些是你亲自做的，哪些只是熟悉？
- guild_web 没有 AI，为什么和这个岗位相关？
- 你现在最大的短板是什么？

