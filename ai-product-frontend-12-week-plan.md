# AI 产品型前端：12 周系统补齐 + 面试闭环学习计划

> 基于 `A-todos/career-capability-gap-plan.md` 制定。  
> 执行原则：Demo 是脊柱。所有学习尽量转化为 Demo 可演示增量、同仓产物或面试证据。

## A. 面试能力地图

说明：权重表示相对投入优先级，不要求加总为 100%。

| 能力项 | 梯队 | 类型 | 证明方式 | 权重 |
|---|---:|---|---|---:|
| 前端基础恢复 | 1 | A | Demo 组件、手写题、代码解释 | 8% |
| 浏览器、网络与流式协议 | 1 | A | SSE Chat、结构化流解析、面试卡 | 8% |
| 状态一致性与数据流 | 1 | A/B | Demo 状态机、设计笔记 | 10% |
| AI 产品前端架构 | 1 | A | message/run/tool/file/preview 全链路 | 10% |
| AI 产品交互与 UX | 1 | A | 状态文案、confirm/retry/cancel 交互 | 7% |
| AI 应用能力边界 | 1/2 | A/B | prompt、tool calling、golden cases；RAG/eval 口述 | 7% |
| LLM 输出安全与前端安全 | 1 | A | sanitize、postMessage 校验、安全卡 | 7% |
| 前端性能与体验稳定性 | 1 | A/B | 长消息优化、性能复盘 | 6% |
| 作品集 Demo | 1 | A | 5 分钟可演示主项目 | 12% |
| 前端系统设计面试 | 1 | B | 5 道系统设计口述稿 | 6% |
| 生产交付与问题排查 | 1 | A/B | 部署、最小 SSE 后端、排查手册 | 7% |
| 面试表达与技术方案表达 | 1 | B | 项目故事、Demo 设计文档 | 6% |
| 工程质量与测试 | 2 | A/B | mock SSE、状态机测试、2-3 个用例 | 4% |
| 轻后端与 AI 应用闭环 | 2 | A/B | 最小 SSE 后端 + 后端实体/接口/状态机设计，半周代码时间盒 | 5% |
| 鉴权与企业应用基础 | 2 | B/C | 权限边界口述，Demo 轻量资源归属即可 | 2% |
| 现代 React / SSR / RSC | 2 | C | 口述 SSR/CSR/RSC 取舍，不主线化 | 2% |
| 前端工程化加分项 | 2 | B/C | guild_web 项目故事，轻量包边界说明 | 3% |
| 可观测 UI / 数据可视化 | 2 | A/B | timeline 进 Demo；log/trace viewer 口述或轻量附属 | 2% |
| 可访问性与国际化 | 3 | C | 检查表、英文/出海面试表达 | 1% |
| 英语工程表达 | 3 | C | 1 分钟自我介绍、2 分钟 QPilot 英文稿 | 2% |
| AI Coding 协作纪律 | 贯穿 | B | prompt 模板、AI 输出审查记录 | 每周 |
| 岗位筛选与职业边界 | 贯穿 | C | JD 5 分钟筛选表、面试必问清单 | 每周 |

类型说明：

- A：直接做进脊柱 Demo。
- B：同仓附属产物，如 README、设计文档、golden cases、性能复盘、排查手册、面试卡。
- C：不硬塞进 Demo，用已有项目故事、清单或口述证明。

## B. 脊柱 Demo 规格

### 产品目标

做一个面向开发者的 AI Code Review 工作台：用户输入需求或粘贴 diff，AI 以流式方式分析，展示 tool call 过程，生成文件级 review 建议，可查看 diff、预览结果，并支持取消、重试、确认应用、失败解释。

### 非目标

- 不做完整 IDE。
- 不做真实模型训练。
- 不做完整 RAG 平台。
- 不做完整 SSO。
- 不做微前端大仓。
- 不做真实生产日志平台。
- 不把 QPilot / backagent / backagent-web 直接 fork 或改名当作品集；它们只作为学习参考和项目故事证据。作品集必须是独立 Demo。

### 核心用户流程

1. 用户输入 review 任务。
2. 前端创建 `run`，打开 SSE。
3. 消息流逐步展示：assistant 文本、tool call、结构化 review chunks。
4. 用户查看文件树和 diff。
5. 用户预览结果或查看 mock preview。
6. 用户选择 confirm apply / reject / retry / cancel。
7. 出错时显示可理解失败态，并保留 run id 用于排查。

### 数据模型与状态机

```ts
type RunStatus = 'idle' | 'running' | 'tooling' | 'failed' | 'cancelled' | 'done';

type Message = {
  id: string;
  runId: string;
  role: 'user' | 'assistant' | 'system' | 'tool';
  content: string;
  status?: 'streaming' | 'done' | 'error';
};

type ToolCall = {
  id: string;
  runId: string;
  name: string;
  status: 'pending' | 'running' | 'success' | 'failed' | 'skipped';
  input?: unknown;
  output?: unknown;
  startedAt?: number;
  endedAt?: number;
};

type FileChange = {
  id: string;
  path: string;
  type: 'added' | 'modified' | 'deleted';
  oldContent?: string;
  newContent?: string;
  status: 'suggested' | 'applied' | 'rejected';
};

type PreviewState = {
  status: 'idle' | 'starting' | 'ready' | 'refreshing' | 'error';
  url?: string;
  errorMessage?: string;
};
```

状态机：

- 主线：`idle -> running -> tooling -> running -> done`
- 异常：`running/tooling -> failed -> retry -> running`
- 取消：`running/tooling -> cancelled`
- 应用：`done -> applying -> applied/rejected`

### 版本验收

v1：

- Chat 流式输出
- tool call timeline
- cancel / retry / error
- 基础状态机
- 结构化数据 mock
- 系统设计笔记 1

v2：

- 文件树 + diff
- iframe preview / mock preview
- Markdown sanitize
- postMessage origin 校验
- mock SSE 测试 2-3 个
- 性能复盘
- 系统设计笔记 2-3

可部署版：

- 最小 SSE 后端 `/api/chat`
- mock tool calling
- run id / request id 日志
- 本地一键跑或可访问部署
- README + 技术设计文档 + 排查手册

### README / 设计文档必须包含

- 产品目标与非目标
- 用户流程
- 数据模型
- 状态机
- SSE 协议与事件格式
- 结构化流式解析方案
- 安全处理：sanitize、postMessage、敏感操作确认
- 性能处理：长消息、diff、timeline
- 部署方式
- 排查手册
- trade-off 与后续优化

## C. 12 周节奏

### 第 1 周：前端手感与 Demo 骨架

- 本周面试目标：能回答“你如何从 0 设计一个复杂 React 页面骨架”。
- 对应手册章节：1.1、1.3、4.1。
- 讲解清单：React 组件边界、状态分层、TypeScript 模型、AI Coding 使用纪律。
- 练习清单：手写 Modal/Tabs/Form 中任意 2 个；定义 Demo 数据类型。
- Demo 增量：创建 AI Code Review 工作台静态骨架，三栏布局 Chat / Timeline / Diff Preview。
- 面试卡清单：React 状态放哪里；复杂组件如何拆分。
- 非技术练习：记录一次 AI 协作开发：任务、AI 输出、人工审查。

验收标准：

- [ ] 三栏 UI 可运行
- [ ] TS 数据模型初版
- [ ] 完成 10 道 JS/TS/React 手写题
- [ ] 至少一次不用 AI 写核心组件
- [ ] AI 使用复盘 1 条

超时取舍：保 Demo 骨架和 TS 类型，砍样式细节。

### 第 2 周：状态机与竞态

- 本周面试目标：能回答“Chat/tool/diff/preview 多状态如何同步，如何避免竞态”。
- 对应手册章节：1.3、1.10。
- 讲解清单：状态机、stale response、cancel/retry/rollback、URL/全局/服务端状态边界。
- 练习清单：画 run 状态机；实现 cancel/retry mock。
- Demo 增量：`run.status` 驱动 Chat 与 Timeline 联动；支持 cancel/retry。
- 面试卡清单：状态竞态；旧请求覆盖新状态；状态机设计。
- 非技术练习：QPilot 1 分钟故事初稿。

验收标准：

- [ ] run 状态机图
- [ ] cancel/retry 可演示
- [ ] 累计完成 20 道 JS/TS/React 手写题
- [ ] 系统设计笔记：状态机与 trade-off

超时取舍：保状态正确，砍动画。

### 第 3 周：SSE 与流式 Chat

- 本周面试目标：能回答“SSE、WebSocket、fetch stream 怎么选”。
- 对应手册章节：1.2、1.4。
- 讲解清单：SSE 定义、事件格式、重连、AbortController、Nginx buffering 风险。
- 练习清单：用 mock SSE 生成 assistant chunks；支持 abort。
- Demo 增量：Chat 区支持流式输出、停止生成、错误提示。
- 面试卡清单：SSE/流式；AbortController；Nginx buffering。
- 非技术练习：JD 筛选表初版。

验收标准：

- [ ] 流式文本可演示
- [ ] cancel 可中断流
- [ ] SSE 面试卡 1 张

超时取舍：保流式协议和取消，砍真实后端。

### 第 4 周：Tool Timeline 与 AI 产品 UX

- 本周面试目标：能回答“AI 产品如何让用户知道 AI 正在做什么”。
- 对应手册章节：1.4、1.5。
- 讲解清单：tool call 状态、渐进披露、等待感、失败态文案、用户掌控感。
- 练习清单：设计状态文案表；实现 tool call 展开/折叠。
- Demo 增量：Tool timeline 支持 pending/running/success/failed，带耗时和错误。
- 面试卡清单：Tool call UI；AI 失败态；用户掌控感。
- 非技术练习：QPilot 3 分钟故事初稿。

验收标准：

- [ ] timeline 可演示
- [ ] 状态文案表
- [ ] 系统设计笔记：Chat + tool call

超时取舍：保 timeline 状态，砍图标/视觉润色。

### 第 5 周：Prompt、Tool Calling 与结构化输出

- 本周面试目标：能回答“如何让 LLM 输出稳定可解析”。
- 对应手册章节：1.2、1.6。
- 讲解清单：prompt 约束、tool schema、structured output、partial JSON、golden cases。
- 练习清单：定义 review 输出 schema；写 20 条 golden cases。
- RAG/eval 口述练习：用 30 分钟讲清 chunk、embedding、retrieval、rerank、golden cases、回归评估，不搭系统。
- Demo 增量：流式解析结构化 review chunks，展示到文件建议列表。
- 面试卡清单：结构化流式解析；tool calling；golden cases。
- 非技术练习：AI Coding prompt 模板：写功能、补测试。

验收标准：

- [ ] review schema
- [ ] partial JSON 解析 demo
- [ ] 20 条 golden cases
- [ ] RAG/eval 5 分钟口述稿
- [ ] 系统设计笔记：structured output

超时取舍：保 schema 和解析，RAG/eval 只口述。

### 第 6 周：LLM 输出安全与确认机制

- 本周面试目标：能回答“LLM 输出为什么危险，前端如何安全渲染”。
- 对应手册章节：1.7、1.5。
- 讲解清单：XSS、sanitize、prompt injection、越权工具调用、敏感操作确认。
- 练习清单：写恶意 Markdown case；设计 confirm apply 流程。
- Demo 增量：Markdown sanitize、confirm apply/reject、危险操作提示。
- 面试卡清单：LLM 输出安全；postMessage origin；敏感操作确认。
- 非技术练习：oncall / 加班 / AI 核心业务追问话术。

验收标准：

- [ ] sanitize 生效
- [ ] confirm apply 可演示
- [ ] 安全检查清单
- [ ] 系统设计笔记：safety boundary

超时取舍：保 sanitize 和确认，砍完整权限系统。

### 第 7 周：File Diff 与 Preview

- 本周面试目标：能回答“文件变更、diff、preview 如何联动”。
- 对应手册章节：1.3、1.4、1.10。
- 讲解清单：file_change 模型、diff 状态、preview 状态、iframe/postMessage。
- 练习清单：实现文件树、选中文件、diff 视图；mock preview。
- Demo 增量：文件树 + diff + preview 三者联动。
- 面试卡清单：Diff/preview 系统设计；iframe 安全。
- 非技术练习：guild_web 1 分钟故事初稿。

验收标准：

- [ ] 文件树可选中
- [ ] diff 可展示
- [ ] preview 状态可变更
- [ ] 系统设计笔记：diff/preview

超时取舍：保 diff 联动，preview 可先 mock。

### 第 8 周：测试与性能复盘

- 本周面试目标：能回答“AI 前端复杂交互如何测试和优化”。
- 对应手册章节：1.8、2.1、2.6。
- 讲解清单：mock SSE、状态机测试、React Profiler、长消息/长日志性能。
- 练习清单：写 2-3 个测试；做一次 Profiler 分析。
- Demo 增量：增加 mock SSE 测试、长消息性能优化、性能复盘文档。
- 面试卡清单：mock SSE 测试；长列表/长消息性能；上线前如何防回归。
- 非技术练习：guild_web 3 分钟故事初稿。

验收标准：

- [ ] 2-3 个测试
- [ ] 性能复盘
- [ ] Demo v2 可演示

超时取舍：保关键测试和性能复盘，砍大而全 E2E。

### 第 9 周：最小 SSE 后端 + 后端建模

- 本周面试目标：能回答“AI 应用全栈偏前端如何打通最小闭环”。
- 对应手册章节：2.2、1.11。
- 讲解清单：Express/Node SSE handler、run id、request id、超时、错误事件、后端实体模型、错误码。
- 练习清单：写最小 SSE 接口；mock tool calling；打结构化日志；画 user/project/run/message/tool_call/file_change 实体关系。
- Demo 增量：前端接最小 SSE 后端，不再只靠前端 mock。
- 面试卡清单：最小 SSE 后端；AI 应用后端数据模型；run id/request id；超时和错误恢复。
- 非技术练习：feed-ai-rankings 轻后端故事提纲。

验收标准：

- [ ] `POST /api/runs` 可创建 run，或用 `/api/chat` 包含等价创建逻辑
- [ ] `GET /api/runs/:id/events` 或 `/api/chat` SSE 可推流
- [ ] `POST /api/runs/:id/cancel` 或等价 cancel 逻辑可演示
- [ ] mock tool calling
- [ ] request id / run id 日志
- [ ] 后端实体模型图：user、project、run、message、tool_call、file_change
- [ ] 错误码 4-6 个：如 `RUN_NOT_FOUND`、`RUN_CANCELLED`、`TOOL_FAILED`、`UNAUTHORIZED_PROJECT`、`STREAM_TIMEOUT`
- [ ] 不扩成完整后端项目

超时取舍：保 SSE 后端、实体模型、错误码；砍独立 messages CRUD、完整分页/API 版本、数据库迁移，先内存存储。

### 第 10 周：部署、监控与排查

- 本周面试目标：能回答“AI 一直转圈怎么查，SSE 断了怎么查”。
- 对应手册章节：1.11、2.3。
- 讲解清单：构建、部署、Nginx/SSE、sourcemap、日志、trace、P95/P99、权限边界、后端 run 状态机、超时/取消/幂等、Redis 使用场景。
- 练习清单：部署 Demo 或提供一键本地跑；写三类排查手册；补一页后端可靠性口述稿。
- Demo 增量：可访问或一键本地跑；排查 checklist。
- 面试卡清单：生产排查；Nginx buffering；鉴权边界；Redis 在 AI 应用里的使用场景。
- 非技术练习：JD 5 分钟筛选模板 v2。

验收标准：

- [ ] Demo 可访问或一键跑
- [ ] 部署说明
- [ ] 页面打不开 / AI 转圈 / SSE 断线排查手册
- [ ] 后端版 run 状态机口述稿：created、running、tooling、failed、cancelled、done
- [ ] 日志字段清单：request id、run id、user id、project id、tool call id、error code、duration
- [ ] Redis 场景口述：event buffer、rate limit、distributed lock、session cache；不要求实现

超时取舍：保一键跑和排查手册，砍复杂监控平台。

### 第 11 周：系统设计与项目故事

- 本周面试目标：能完成 5 道系统设计题和 3 个真实项目 1/3 分钟讲述。
- 对应手册章节：1.10、1.12、2.5。
- 讲解清单：系统设计答题框架、trade-off、项目六句话、工程化故事。
- 练习清单：整理前 3 份系统设计笔记；写 QPilot/guild_web/guild_mp 故事；补齐 5 道系统设计题口述稿。
- Demo 增量：Demo 技术设计文档初版。
- 面试卡清单：Agent 工作台系统设计；Chat+tool+diff+preview；Monorepo 工程治理。
- 非技术练习：英文自我介绍初稿。

验收标准：

- [ ] 5 道系统设计提纲
- [ ] Demo 技术设计文档初版
- [ ] 三个项目 1/3 分钟稿

5 道系统设计题必须点名覆盖：

- 设计一个 AI Agent 工作台。
- 设计一个 Chat + tool call + file diff + preview 系统。
- 设计一个长对话消息流和虚拟列表。
- 设计一个前端文件变更管理与预览刷新系统。
- 设计一个多端 AI 助手页面。

超时取舍：保 QPilot 与 Demo，guild_mp/guild_web 可先 1 分钟。

### 第 12 周：投递闭环与模拟面试

- 本周面试目标：能拿着 Demo、项目故事、面试卡开始投递。
- 对应手册章节：3.1、3.2、4.2、1.12。
- 讲解清单：英文工程表达、JD 筛选、职业边界、综合模拟面试。
- 练习清单：完成 README、面试卡整理、英文 QPilot、JD 筛选清单。
- Demo 增量：README 完成，5 分钟演示脚本完成。
- 面试卡清单：综合卡包：SSE、状态、LLM 安全、UX、性能、排查、系统设计。
- 非技术练习：oncall 追问模拟对话；英文 2 分钟 QPilot。

验收标准：

- [ ] 5 分钟 Demo 演示
- [ ] README + 技术设计文档
- [ ] 面试卡包
- [ ] 面试卡落盘到同仓 `interview-cards/`，按 `01-sse.md`、`02-state-race.md` 这类序号命名
- [ ] JD 筛选模板
- [ ] 英文项目稿

超时取舍：保 Demo 演示和中文面试，英文只保自我介绍 + QPilot。

## D. 面试故事库计划

### QPilot Code Agent

证据：

- `my-all-projects/qpilot-code/project-context.json`
- `my-all-projects/qpilot-code/interview-prep.zh.md`
- `backagent/README.md`
- `backagent-web/README.md`
- `backagent-web/src/hooks/useAgent.ts`
- `backagent-web/src/hooks/useFileSync.ts`
- `backagent-web/src/pages/Chat/components/preview/H5Preview.tsx`
- `backagent/src/utils/sse.ts`
- `backagent/src/services/streamManager.ts`

能力标签：SSE、MCP/tool calling、Agent UI、状态一致性、沙箱、preview、postMessage、安全、可观测性、部署排查。

1 分钟提纲：

> QPilot 是企业级 AI 编程平台，前端 React/Zustand/Sandpack，后端 Express + Claude Agent SDK + MCP，核心体验是把 Agent 执行过程通过 SSE 流式展示，并把 tool call、文件变更、预览和部署状态串起来。

3 分钟提纲：

- 背景：AI 编程平台，设计稿/自然语言转代码。
- 链路：SSE + tool call + file diff + preview。
- 工程：沙箱、部署、可观测性、失败恢复。
- 取舍：SSE vs WebSocket、状态拆分、preview 安全。

8 分钟提纲：

- 用户输入如何进入前端 session。
- 前端如何订阅 SSE 并渲染消息/tool。
- 文件变更如何进入 file sync / diff。
- iframe preview 如何启动、刷新、失败。
- 沙箱 / deploy / trace 如何支撑生产排查。

待补充事实：

- 你个人实际负责哪些模块。
- 真实上线指标、性能数据、事故/bug 复盘。
- 是否亲自改过 `useAgent/useFileSync/H5Preview`。

### guild_web

证据：

- `my-all-projects/guild_web/interview-prep.zh.md`

能力标签：Monorepo、Nuxt SSR/CSR、多宿主、性能分包、可观测性、复杂前端工程化。

1 分钟提纲：

> guild_web 是腾讯频道 Web 总仓，pnpm + lerna 管 6 个业务应用和 11 个公共包，覆盖 PC Web、H5、Electron、QQ 浏览器等宿主。

3 分钟提纲：

- Monorepo 治理。
- SSR/CSR 与 manualChunks。
- 多宿主 adapter。
- Aegis/Datong/OpenTelemetry。

8 分钟提纲：

- 从多端复用讲包边界。
- 从性能讲 SSR/CSR 与分包。
- 从稳定性讲监控和 sourcemap。
- 从工程治理讲 pnpm/lerna/CI。

待补充事实：

- 你个人负责的具体页面/组件。
- 性能优化指标是否可公开。
- 是否有真实 CR 或上线结果。

### guild_mp

证据：

- `my-all-projects/guild-mp/interview-prep.zh.md`

能力标签：小程序分包、主包 2M、预加载、跨分包类型安全、Feed 预取、Aegis 监控。

1 分钟提纲：

> guild_mp 是 QQ 频道微信小程序，用原生小程序 + TS + mini-stores，1 主包 + 16 分包，主包守住 2M，承载频道、帖子、讨论组、AI 问问。

3 分钟提纲：

- 主包红线。
- 16 分包与 preloadRule。
- requireAsyncModule 类型安全。
- Feed 预取和 setData 优化。

8 分钟提纲：

- 包体积和加载时序。
- 跨包类型安全。
- 性能优化。
- 监控、风控、失败兜底。

待补充事实：

- Feed 预数据、邮箱登录、AI 应用卡链接分发的具体实现范围。
- 可量化结果。

### feed-ai-rankings

证据：

- `backend-sparse/application/channel-ai/feed-ai-rankings/docs/ARCHITECTURE.md`
- `backend-sparse/application/channel-ai/feed-ai-rankings/service/click_sync_handler.go`

能力标签：轻后端、定时任务、Redis 双槽位、状态机、自动发布兜底、日志排查。

1 分钟提纲：

> feed-ai-rankings 是 AI 应用帖子榜单服务，维护 pending/global 双榜单，读写分离，用 Redis 双槽位避免读写竞态。

3 分钟提纲：

- 服务定位。
- pending/global。
- syncSlot/globalSlot。
- ClickSync。
- PublishPending。
- 自动发布兜底。

8 分钟提纲：

- 双槽位状态机。
- Lua 原子切换。
- 读路径冻结快照。
- ClickSync handler 的日志和自动发布。

待补充事实：

- 你个人改动范围。
- 是否参与双槽位设计。
- 是否处理过线上问题。
- 注意：文档标明 2026-07-16 ClickSync 定时任务已停用，面试必须说清当前状态，不能说它仍在线跑。

## E. 防散焦与压缩预案

失败周定义：

- 若某周结束时脊柱 Demo 没有任何可演示增量，该周视为失败周。
- 失败周后的下一周必须先补 Demo 增量，再学新知识。
- 例外：第 11-12 周可演示增量可以是 README、设计文档、系统设计稿、面试卡包，但必须能服务投递证据。

### 最容易走偏的 5 件事

1. 开第二个作品集主项目。  
   拦截：所有新想法先问“能否并入 AI Code Review 工作台”。

2. 把 RAG/eval 做成完整平台。  
   拦截：12 周只做 golden cases 和口述链路，不搭完整流水线。

3. 把后端做深。  
   拦截：第 9 周只做最小 SSE 后端和后端设计表达，超过半周就停。验收看设计文档、面试卡和最小代码，不看可上线后端。

4. 过度生产化。  
   拦截：只保部署说明、排查手册、基础日志，不做日志平台全家桶。

5. 英语备考化 / 求职 CRM 化。  
   拦截：英语只服务 1 分钟自我介绍和 2 分钟 QPilot；JD 只做筛选模板。

### 如果只剩 8 周

保留：

- 第 1-2 周：基础 + 状态
- 第 3-4 周：流式 + tool timeline + UX
- 第 5 周：结构化输出 + 安全
- 第 6 周：diff/preview + 测试
- 第 7 周：最小后端 + 部署排查
- 第 8 周：系统设计 + 面试材料

砍掉：

- RAG/eval 深挖
- SSR/RSC
- 微前端/Module Federation
- 可访问性/i18n 深练
- 英语扩展，只保核心稿
- 完整 E2E，只保 2-3 个关键测试

## F. 面试卡样例

### 卡 1：SSE / 流式响应

可能问法：

- AI Chat 为什么用 SSE，不用 WebSocket？
- SSE 断线后如何恢复？
- Nginx 反代 SSE 有什么坑？
- 前端如何取消一次流式生成？

60 秒回答骨架：

> SSE 是服务端向浏览器持续推送事件的 HTTP 协议，适合 AI Chat 这种主要 server-to-client 的流式场景。相比 WebSocket，它更轻、HTTP 兼容性更好，也天然有 event id / Last-Event-ID 的恢复模型。前端用 AbortController 取消请求，服务端要处理连接关闭。生产里要注意 Nginx buffering，否则流会被缓冲成一坨返回。

3 分钟深挖：

我会从四层设计：协议层用 SSE event 格式；前端层维护 run id、last event id、AbortController；服务端层按 chunk 推送 message/tool/error/done；网关层关闭 buffering，设置合理 timeout。代价是 SSE 主要是单向通信，如果客户端也要高频发送事件，WebSocket 更合适。断线恢复如果服务端没有持久化 event buffer，就只能退化为重新发起 run 或从已持久化消息恢复。

结合已有项目：

QPilot 材料显示后端基于 Claude Agent SDK + MCP 暴露 SSE，前端用 fetch-event-source 接收 tool_use/tool_result，并提到 Nginx `proxy_buffering` 与 `X-Accel-Buffering`。证据见 `my-all-projects/qpilot-code/interview-prep.zh.md`、`backagent/src/utils/sse.ts`、`backagent-web/src/hooks/useAgent.ts`。你个人是否亲自负责这块：待用户补充。

追问与应对：

- SSE 如何鉴权？fetch-event-source 可带自定义 header；原生 EventSource 不方便带 Authorization。
- 服务重启怎么办？如果没有持久 event buffer，退化为消息历史恢复或重新 run。
- 为什么不是 WebSocket？AI 生成主要单向推送，SSE 更简单；双向高频协作才考虑 WebSocket。

不该怎么答：

- “因为 SSE 比 WebSocket 新/高级。”
- “前端收到字符串 append 就行。”
- “断线自动重连，不用管服务端。”

### 卡 2：状态竞态与一致性

可能问法：

- 旧请求返回覆盖新状态怎么办？
- Chat、tool call、diff、preview 状态怎么设计？
- cancel/retry 会带来什么状态问题？
- 为什么需要状态机？

60 秒回答骨架：

> 复杂 AI 前端不能只靠几个 boolean。一次 Agent run 同时影响消息、工具、文件、预览，所以要用 run id 作为主线，把 message、tool_call、file_change、preview_state 关联起来。每次异步返回都校验 run id 和 request version，旧响应直接丢弃。cancel/retry 不是简单改 UI，而是状态机转移：running 到 cancelled，retry 创建新 run 或新 attempt。

3 分钟深挖：

我会先把状态分层：本地 UI 状态、run 状态、服务端持久状态、URL 状态。然后定义核心实体：Run、Message、ToolCall、FileChange、PreviewState。竞态处理靠三件事：请求携带 run id / attempt id；返回时校验当前 active run；AbortController 尽量取消旧请求。代价是数据模型复杂一些，但换来可测试和可排查。对于 optimistic update，要有失败回滚；对于 preview refresh，要防止旧 iframe ready 覆盖新 preview。

结合已有项目：

QPilot 总结材料中提到 `useAgent` 负责 SSE 与消息流，`useFileSync` 负责文件同步，两者通过 store 解耦；H5Preview 曾从轮询重构为状态机并用 inflight token / AbortController 防并发。证据见 `my-all-projects/qpilot-code/interview-prep.zh.md`、`backagent-web/src/hooks/useAgent.ts`、`backagent-web/src/hooks/useFileSync.ts`、`backagent-web/src/pages/Chat/components/preview/H5Preview.tsx`。你个人负责范围：待用户补充。

追问与应对：

- 状态放 Zustand 还是组件里？跨组件、跨生命周期的 run/message/file/preview 放 store；临时 UI 展开态可本地。
- retry 复用 run 还是新建 run？看产品语义。为了可追溯，常用 run + attempt 或新 run。
- 如何测试？mock SSE 事件顺序，测试 stale response、cancel、retry、failed。

不该怎么答：

- “用 loading 控制就行。”
- “请求回来 setState，后来的覆盖前面的。”
- “竞态一般不会发生。”

### 卡 3：LLM 输出安全

可能问法：

- LLM 输出 Markdown 能直接渲染吗？
- AI 生成 HTML / code block 有什么风险？
- iframe preview 怎么做安全隔离？
- prompt injection 会影响前端吗？

60 秒回答骨架：

> LLM 输出本质是不可信输入，不能直接 `dangerouslySetInnerHTML`。Markdown 要经过白名单 sanitize，链接、HTML、代码块都要处理。iframe preview 要 sandbox，并校验 postMessage origin。工具调用也要做权限边界，不能因为模型说要读某个文件就直接执行。

3 分钟深挖：

我会分三层：内容安全、执行安全、通信安全。内容安全是 Markdown/HTML sanitize，禁危险标签和事件属性；执行安全是 tool calling 的 schema 校验、资源归属校验、敏感操作二次确认；通信安全是 iframe sandbox 和 postMessage origin 校验。代价是体验上会限制部分富内容展示，但 AI 产品更要优先防止越权、XSS 和误操作。对于 prompt injection，前端至少要展示来源、风险提示，并避免把用户不可见的敏感上下文暴露给模型。

结合已有项目：

QPilot 总结材料明确提到 H5 preview 的 postMessage origin 校验、iframe preview、feature flag 灰度和工具调用展示。证据见 `my-all-projects/qpilot-code/project-context.json`、`my-all-projects/qpilot-code/interview-prep.zh.md`、`backagent-web/src/pages/Chat/components/preview/H5Preview.tsx`。具体 sanitize 是否已有实现：待用户补充或后续源码核对。

追问与应对：

- sanitize 会不会破坏代码展示？代码块按文本渲染并高亮，不执行 HTML。
- postMessage 怎么校验？校验 origin、source、message type，并只接受白名单字段。
- tool 权限放前端还是后端？前端做提示和防误触，最终权限必须后端校验。

不该怎么答：

- “模型输出一般可信。”
- “Markdown 渲染库会自动保证安全。”
- “iframe 隔离了就不用管 postMessage。”
