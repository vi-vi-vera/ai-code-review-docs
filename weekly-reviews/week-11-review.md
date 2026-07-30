# 第 11 周复盘：系统设计与项目故事

## 本周结论

第 11 周是一次关键转向：从“继续堆 Demo 功能”转成“把前 10 周的 Demo 和真实项目经验讲成面试答案”。

这一周没有继续加大功能，而是把 AI Code Review Workbench 的产品目标、非目标、数据模型、状态机、协议、安全、性能、测试、排查和 trade-off 串成系统设计；同时把 QPilot、guild_web、guild_mp 三个真实项目整理成可口述的项目故事。

本周最重要的收获是：面试不是把技术点背出来，而是把问题、边界、取舍和证据组织成一条可信叙事。

## 本周产物

- 第 11 周纯知识文档：
  - `A-todos/knowledge-points/11-system-design-and-project-story.md`
- Demo 系统设计文档：
  - `A-todos/demo-design-notes/05-ai-code-review-workbench-system-design.md`
- 5 道系统设计题提纲：
  - `A-todos/demo-design-notes/06-system-design-question-outlines.md`
- 系统设计面试卡：
  - `A-todos/interview-cards/21-ai-code-review-workbench-system-design.md`
- 项目故事库：
  - `A-todos/interview-cards/22-project-stories-qpilot-guild.md`
- 进度表更新：
  - `A-todos/learning-progress.md` 第 11 周记录

## 本周完成的验收

- 系统设计前置知识验收：通过。
  - 不一上来列组件。
  - 先明确目标和非目标。
  - 围绕用户流程拆数据模型、状态流、协议、安全、性能和排查。
- AI Code Review Workbench 5 分钟系统设计口述：通过。
- 第 21 系统设计面试卡：完成。
- 5 道系统设计题提纲：完成。
  - 设计一个 AI Agent 工作台。
  - 设计一个 Chat + Tool Call + File Diff + Preview 系统。
  - 设计一个长对话消息流和虚拟列表。
  - 设计一个前端文件变更管理与预览刷新系统。
  - 设计一个多端 AI 助手页面。
- QPilot 90 秒项目故事口述：通过。
- guild_web 60 秒项目故事口述：通过。
- guild_mp 60 秒项目故事口述：通过。

## 系统设计口述定稿

我会先把它定义成一个 AI Agent 类工作台。用户提交 review 任务后，系统创建一次 `Run`，通过 SSE 流式返回 assistant message、tool status、structured finding、done/error。前端用 Chat 展示对话，用 Tool Timeline 展示 AI 正在做什么，用 Diff Preview 展示文件级修改和结构化 findings，并提供 apply、reject、cancel、retry。

非目标是完整 IDE、真实模型训练、完整后端平台和完整权限系统。当前目标是证明 AI 产品前端的核心闭环：流式输出、工具过程可见、文件变更可确认、状态能收口、问题能排查。

数据模型上，我会以 `Run` 为中心。`Message`、`ToolCall`、`FileChange` 都挂在 `Run` 下，`ReviewFinding` 表示结构化 review 结果。`PreviewState` 独立出来，因为 run done 不代表 preview ready，用户 apply 文件后 run 不一定重跑，但 preview 可能需要 refresh。状态上用显式 run status，比如 running、tooling、failed、cancelled、done；message 用 streaming、done、error；`canCancel / canRetry` 这类能力从状态派生，避免多个 boolean 导致互斥状态混乱。

协议上我会用 SSE，因为当前主要是服务端向前端单向推送生成结果。事件包括 `run_created / tool_status / message_delta / done / error`。前端不能直接 parse network chunk，而是用 parser 等完整 SSE frame 后再 parse。所有事件都带 run id，前端消费前先校验，cancel/retry 后旧事件不能写进新 run，避免 stale response。

质量上，我会处理几个边界：LLM 输出要 sanitize；敏感操作要 confirm，但真正权限由后端校验；iframe preview/postMessage 要校验 origin、source、type、payload 和 previewId；长消息、长日志、长 diff 要考虑性能；测试优先覆盖状态机、stream abort、parser、validator、sanitize；线上排查用 requestId/runId 串浏览器 Network、SSE event 和后端日志。

当前 Demo 用最小 Node backend 和内存 Map 打通闭环。生产会继续补数据库、项目权限、event buffer、真实 sandbox、Redis、监控和部署配置。

## 项目故事收口

### QPilot Code Agent

通过版重点：

- QPilot 是企业级 AI 编程工作台。
- 复杂点不是 Chat，而是一次 Agent run 同时牵动消息流、tool call、文件变化、预览和部署状态。
- 个人边界说清：深度参与前端 Agent 体验和交付链路相关模块，不包装成整个平台 owner。
- Demo 是对真实项目经验的抽象。

### guild_web

通过版重点：

- guild_web 是腾讯频道 Web 平台前端总仓。
- 复杂点是多应用、多宿主、多公共包一起演进。
- 能讲 pnpm workspaces、lerna independent、packages、adapter/composable、Nuxt SSR/CSR、manualChunks、Aegis/Datong/OpenTelemetry。
- 它和 AI Demo 互补：一个证明复杂工程化经验，一个证明 AI 产品前端闭环。

### guild_mp

通过版重点：

- guild_mp 是 QQ 频道微信小程序端。
- 最大约束是主包 2M 红线，同时业务复杂。
- 能讲主包收敛、16 分包、pkg-pb/pkg-worker、preloadRule、类型安全懒加载、Feed 预数据、setData 优化。
- 体现移动端性能和小程序工程化能力。

## 本周真正掌握的知识点

- 系统设计要从目标和非目标开始，不从组件列表开始。
- `Run` 是 AI Agent 类产品里组织 message、tool、file、finding、preview 的核心实体。
- `PreviewState` 要独立，因为 run 生命周期和预览生命周期不同。
- SSE 适合当前单向流式 Demo，WebSocket 更适合高频双向协作。
- 前端系统设计要覆盖协议、安全、性能、测试和排查，不只讲 UI。
- 项目故事要讲“真实背景、问题、职责、方案、难点、结果”，而不是堆技术栈。
- 没有真实指标时不要编造，可以说“这里缺可公开指标，面试会保守表达”。
- 作品集 Demo 和真实项目故事要互相支撑：Demo 证明可演示能力，项目故事证明真实工程经验。

## 是否跑偏

没有。

- 没有继续无止境加 Demo 功能。
- 没有把第 11 周做成新功能周。
- 没有把 guild_web 硬包装成 AI Agent 项目。
- 没有把 QPilot 全平台能力包装成个人 owner。
- 没有给项目故事编造指标。
- 没有把系统设计讲成组件清单。

本周边界守住了：把前 10 周 Demo 和真实项目经验转成系统设计与项目表达。

## 仍有缺口

- 5 道系统设计题目前是提纲，还没有逐题做完整口述训练。
- 项目故事仍缺真实指标、CR、issue、事故复盘等可公开证据。
- 还没有英文 QPilot 项目稿。
- 还没有 5 分钟 Demo 演示脚本。
- 面试卡数量已经多，需要第 12 周整理成投递前卡包。
- README、技术设计文档、项目故事之间还需要形成一条投递叙事。

## 第 12 周第一件事

进入第 12 周：投递闭环与模拟面试。

按当前规则，先生成纯知识文档：

`A-todos/knowledge-points/12-application-loop-and-mock-interview.md`

第 12 周第一步要先理解：

- 5 分钟 Demo 演示脚本怎么讲。
- 面试卡包怎么整理。
- JD 筛选时如何判断岗位是否匹配。
- 英文 QPilot / 自我介绍怎么压到可用。
- 模拟面试怎么从单题练习切到综合问答。

边界提醒：

> 第 12 周不是继续加功能，而是把 Demo、系统设计、项目故事、面试卡整理成可投递、可演示、可模拟面试的一套材料。

验收优先级：

- 先补第 12 周纯知识文档。
- 再写 5 分钟 Demo 演示脚本。
- 再整理面试卡包索引。
- 再做一次综合模拟面试。
