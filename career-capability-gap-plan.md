# AI 产品型前端求职作战手册

## 0. 定位与策略

主线定位：

- AI 产品型前端工程师
- AI 应用全栈偏前端工程师

加分支线：

- 复杂前端 / Web 平台工程师
- 前端工程化能力，不作为短期主战场
- 外企中国岗 / 出海团队，不把纯英文 remote 作为短期主线

一句话策略：

> 用前端能力拿确定性，用 AI 产品体验拿溢价，用生产工程和系统设计表达从初级走向中级。

不优先选择：

- 纯算法 / 模型研究
- SRE / DevOps / 基础设施平台
- 高强度 oncall 的核心稳定性岗位
- ToB 售前解决方案
- 重跨部门推进的产品经理或技术负责人岗位

当前最重要的产出：

- 一个可演示的 AI Agent / AI Code Review 工作台 Demo
- 一套能讲清楚的项目故事
- 一套能筛掉高风险岗位的 JD / 面试问题清单

执行原则：

> Demo 是脊柱。状态一致性、AI 交互、安全、性能、部署排查、系统设计都尽量挂到同一个 Demo 上证明，不平行开太多新坑。

## 1. 第一梯队：必须补，直接服务求职

### 1.1 前端基础恢复

目标：不用 AI 也能独立写、独立判断、独立排查。

需要补齐：

- JavaScript：闭包、原型、事件循环、Promise、模块化、异步控制
- TypeScript：泛型、联合类型、类型收窄、工具类型、接口建模
- CSS：Flex、Grid、定位、层叠上下文、响应式、滚动、文本溢出
- React：hooks、状态设计、effect 边界、组件拆分、性能优化
- 浏览器基础：DOM、事件、渲染流程、缓存、跨域
- Vue：降级为“能讲清现有项目”，不和 React 主线抢时间

完成标准：

- 能不用 AI 写出 Modal、Tabs、Form、Table、Toast。
- 能解释复杂组件的状态来源、渲染路径和副作用边界。
- 能完成 20 道 JS / TS / React 手写题。

### 1.2 浏览器、网络与流式协议

目标：能解释前端请求、缓存、鉴权、流式通信问题。

需要补齐：

- HTTP 状态码、请求头、响应头
- 强缓存、协商缓存、ETag、Cache-Control
- DNS、CDN、TLS 基础
- CORS、Cookie、SameSite、Token 鉴权
- SSE、WebSocket、fetch stream 区别
- AbortController、请求取消、超时、重试
- 结构化流式解析：partial JSON、structured output 边解析边渲染

完成标准：

- 能讲清 SSE 为什么适合 AI 消息流。
- 能解释 fetch stream / SSE / WebSocket 的取舍。
- 能设计一个“边生成、边解析、边渲染”的结构化输出方案。

### 1.3 状态一致性与数据流

目标：解决 AI 产品前端最核心的复杂度：Chat、tool、diff、preview 的状态同步和竞态。

需要补齐：

- 本地状态、全局状态、服务端状态、URL 状态分层
- optimistic update 与失败回滚
- 并发请求竞态、stale response 防护
- cancel、retry、rollback
- 文件变更、预览状态、消息流状态的统一建模
- Chat / tool_call / file_change / preview / run 的状态机

完成标准：

- 能解释“为什么旧请求返回会覆盖新状态”。
- 能设计 Chat、file diff、preview 三者之间的状态同步方式。
- 能画出 Agent run 的状态机：idle、running、tooling、failed、cancelled、done。

### 1.4 AI 产品前端架构

目标：形成区别于普通前端的核心标签。

需要补齐：

- AI message model：user、assistant、system、tool
- Tool call timeline：pending、running、success、failed、skipped
- Markdown / code block 渲染
- 文件树、文件 diff、patch、版本、冲突处理
- iframe preview、postMessage、HMR / full reload
- 长会话性能：虚拟化、增量渲染、分段解析
- token、cost、trace 信息展示
- AI 失败态：超时、模型失败、工具失败、用户取消、重试

完成标准：

- 能画出 AI Agent 前端的数据模型。
- 能讲清一次 Agent run 从用户输入到工具调用再到文件 diff 的 UI 状态流。
- 能做出一个可演示的 AI Chat / AI Code Review 工作台。

### 1.5 AI 产品交互与 UX 设计感

目标：把“会做 AI 前端”升级为“会做 AI 产品体验”。

需要补齐：

- 流式等待感：首 token 前、生成中、工具执行中分别如何反馈
- 渐进披露：默认简洁，必要时展开 tool / log / diff 细节
- 用户掌控感：cancel、retry、undo、confirm、apply、reject
- 人机协同：哪些动作自动执行，哪些动作必须二次确认
- 失败态文案：模型失败、工具失败、无答案、权限不足、超时
- 空态与引导：让用户知道可以输入什么、下一步做什么
- 风险提示：AI 可能出错、代码变更需要 review、敏感操作需确认

完成标准：

- 能为一个 Agent 工作台设计完整状态文案。
- 能说明“为什么这个 AI 交互让用户有掌控感”。
- Demo 中至少包含 cancel、retry、confirm apply、失败解释。

### 1.6 AI 应用能力边界

目标：学到能把 LLM / Agent 能力稳定产品化，而不是转向算法研究或模型训练。

第一梯队：必须会讲清，并能接进产品体验：

- 理解模型能力边界：上下文窗口、幻觉、延迟、成本、结构化输出稳定性
- 设计 prompt：角色、任务、输入约束、输出格式、few-shot、拒答与兜底
- 使用 tool calling / function calling：schema、参数校验、结果回填、错误恢复
- 理解 Agent workflow：plan、act、observe、reflect 的基本流程
- 控制成本和延迟：模型选择、上下文裁剪、缓存、流式输出、超时、降级

第二梯队：进阶加分，先会解释，不要求 12 周内从 0 搭完整系统：

- 做 RAG 基础方案：chunk、embedding、召回、rerank、引用来源、答案可信度提示
- 做 LLM 输出评估：golden cases、人工评分、自动评分、回归集、bad case 归因
- 从 0 搭 RAG + eval 流水线

暂时不需要深入：

- 模型训练、微调、预训练
- Transformer 数学细节
- 论文复现
- GPU / 推理服务底层优化
- 向量数据库内核
- 自研 Agent 框架

完成标准：

- 能独立设计一个 AI 功能闭环：输入、prompt、模型、工具、输出、失败兜底、日志。
- 能解释一个 AI 功能不稳定时，从 prompt、上下文、工具、模型、评估哪层排查。
- 能做 20 条 golden cases，验证 prompt / tool 改动有没有退化。
- 能讲清 RAG / eval 的基本链路，但不要求 12 周内实现完整流水线。

### 1.7 LLM 输出安全与前端安全

目标：AI 前端上线不踩硬风险。

第一优先级：

- Markdown / HTML / LLM 输出 sanitize
- code block 渲染安全
- prompt injection 基础防护
- 越权工具调用防护
- 敏感信息泄漏与日志脱敏
- iframe sandbox
- postMessage origin 校验

第二优先级：

- CSRF：Cookie 鉴权场景
- CSP 基础
- 文件上传安全
- Token 存储方案：cookie、localStorage、memory
- 权限与资源归属校验

完成标准：

- 能说明为什么 LLM 输出不能直接 `dangerouslySetInnerHTML`。
- 能解释 iframe preview 和 postMessage 的安全风险。
- 能设计 tool calling 的权限校验和敏感操作确认。

### 1.8 前端性能与体验稳定性

目标：能定位、优化、量化，不只靠体感说“卡”。

需要补齐：

- Core Web Vitals：LCP、INP、CLS
- DevTools：Network、Performance、React Profiler
- 首屏优化、资源优先级、preload、prefetch
- 代码分包、dynamic import、tree shaking
- 长列表、虚拟列表、长消息滚动性能
- React re-render 优化、memo、selector、状态切片
- 包体积分析与依赖治理

完成标准：

- 能回答“页面首屏慢怎么定位”。
- 能回答“输入框卡顿怎么排查”。
- 能写一篇性能优化复盘，包含指标、定位过程、改动和结果。

### 1.9 作品集 / Demo

目标：把“我学过 AI 前端”变成“我能交付 AI 产品体验”。

建议作品：AI Code Review Chat / AI Agent 工作台。

硬功能范围：

- Chat 流式输出
- tool call timeline
- markdown / code block
- partial JSON / structured output 解析
- 文件 diff
- iframe preview
- cancel / retry / error / confirm apply
- Markdown sanitize、postMessage origin 校验
- 简单性能优化
- 2-3 个测试

完成标准：

- 可以 5 分钟演示完整流程。
- README 写清楚架构、状态模型、难点、取舍、风险、后续优化。
- 简历里能作为个人项目或作品集补充。

### 1.10 前端系统设计面试

目标：从“我做过项目”升级到“给我一个新需求，我能设计”。

必须准备的系统设计题：

- 设计一个 AI Agent 工作台。
- 设计一个 Chat + tool call + file diff + preview 系统。
- 设计一个长对话消息流和虚拟列表。
- 设计一个前端文件变更管理与预览刷新系统。
- 设计一个多端 AI 助手页面。

答题结构：

1. 需求澄清：用户、场景、核心流程、非目标。
2. 数据模型：message、run、tool_call、file_change、preview_state。
3. 状态机：running、cancelled、failed、done。
4. 渲染策略：流式、虚拟列表、增量解析。
5. 错误与安全：重试、回滚、sanitize、权限。
6. 性能与监控：关键指标、日志、trace。
7. 取舍：为什么这样做，有什么代价。

完成标准：

- 每道题能讲 8-10 分钟。
- 能画出数据流和状态机。
- 能说出至少 2 个 trade-off。

### 1.11 生产交付与问题排查

目标：不做 SRE，但能看懂上线链路，线上出问题知道从哪里查。

需要补齐：

- 构建：Vite、环境变量、sourcemap、静态资源 hash、tree shaking
- 发布：CI/CD、灰度、feature flag、回滚
- 部署：Nginx、CDN、对象存储、Node 服务、Docker 基础
- Nginx 与 SSE：proxy_buffering、X-Accel-Buffering、超时
- 多环境：dev、test、staging、prod
- 配置管理：环境变量、配置中心、密钥管理
- 监控：JS error、promise rejection、resource error、LCP、INP、CLS、接口耗时
- 日志：结构化日志、level、request id、trace id、日志脱敏
- trace / metrics：trace、span、QPS、错误率、P95、P99

完成标准：

- 能回答“一个前端项目怎么部署上线”。
- 能回答“AI 一直转圈怎么查”。
- 能回答“SSE 连接断了看哪些日志”。
- 能回答“Nginx 反代 SSE 为什么可能导致流式不生效”。

### 1.12 面试表达与技术方案表达

目标：把能力讲成中级工程师语言。

每个项目准备 6 句话：

1. 业务背景是什么。
2. 我负责什么。
3. 难点是什么。
4. 我怎么设计。
5. 结果是什么。
6. 如果重做会怎么优化。

技术方案表达需要补齐：

- 背景与目标
- 现状问题
- 方案选型
- 数据结构 / 状态机 / 模块边界
- 风险与兜底
- 灰度与回滚
- 监控与验收指标
- 后续优化

完成标准：

- QPilot、guild_web、guild_mp 都能讲 1 分钟、3 分钟、8 分钟版本。
- 能写一份 Demo 的技术设计文档。
- 能回答“为什么这么设计”和“有什么代价”。

## 2. 第二梯队：中级进阶，服务主线但不抢时间

### 2.1 工程质量与测试

需要补齐：

- Vitest / Jest
- React Testing Library
- Vue Test Utils：按需，服务于现有 Vue 项目表达即可
- Playwright E2E
- mock API / mock SSE
- fake timer
- loading / error / retry / cancel 测试
- 状态机测试
- Error Boundary
- ESLint、Prettier、commitlint
- CI quality gate

完成标准：

- 能给 SSE 消息解析、tool call 状态机、错误恢复写测试。
- 能说明哪些场景适合单测、组件测试、E2E。
- 能讲清上线前如何降低回归风险。

### 2.2 轻后端与 AI 应用闭环

目标：具备 AI 应用全栈偏前端的最小能力。

需要补齐：

- Node/Express 或 Go 基础接口
- REST API 设计
- 数据库表设计：session、message、tool_call、file_change、run
- Redis：缓存、过期、会话状态、简单锁
- SSE handler
- job 状态机：pending、running、success、failed、cancelled
- 超时、重试、幂等

边界：

- tool calling、RAG、评估放在“AI 应用能力边界”里理解。
- 这里重点是能写出最小后端闭环。

完成标准：

- 能写一个最小 AI Chat 后端，支持 SSE。
- 能设计 session / message / tool_call 表。
- 能讲清 tool calling 失败后的重试和错误展示。

### 2.3 鉴权与企业应用基础

需要补齐：

- 登录态与会话刷新
- access token / refresh token 基础
- OAuth / SSO 概念
- BFF 鉴权边界
- 路由权限、按钮权限、数据权限
- AI tool 调用的资源归属校验

完成标准：

- 能说明一个企业 AI 产品如何判断用户能不能访问某个项目、文件或工具。
- 能解释前端、BFF、后端分别承担什么权限责任。

### 2.4 现代 React / SSR / RSC

定位：第二梯队。主投 React AI 产品前端时加分，短期不抢 Demo 时间。

需要补齐：

- Next.js 基础路由和数据获取
- SSR / CSR / SSG 的取舍
- React Server Components 基本边界
- Server Actions 概念
- 客户端组件与服务端组件如何分工
- 流式 SSR 与 AI 流式 UI 的关系

完成标准：

- 能解释 SSR / CSR / RSC 的适用场景。
- 能说明为什么某些 AI Chat 交互必须放在客户端组件。

### 2.5 前端工程化加分项

定位：加分支线，不作为短期主战场。

需要补齐：

- pnpm workspace、包边界、版本管理
- 组件库与业务组件边界
- 包发布流程
- Lint 规则沉淀
- 性能预算门禁
- 微前端 / Module Federation 概念
- 构建缓存与 CI 加速

完成标准：

- 能把 guild_web 的 Monorepo 经验讲成工程治理故事。
- 能说明工程化能力如何降低团队协作成本，而不只是“工具配置”。

### 2.6 可观测 UI / 数据可视化

说明：

- tool call timeline 已由 Demo 覆盖。
- 本节重点是加分能力：trace viewer、log viewer、图表和大量日志渲染。

需要补齐：

- timeline UI
- log viewer
- trace viewer
- task status UI
- token / cost usage
- ECharts / Recharts 基础
- 大量日志滚动性能
- 任务状态流转可视化

完成标准：

- 能做一个 tool call timeline。
- 能做一个简单 log viewer，支持长日志滚动。
- 能把 Agent run 的状态、耗时、错误、token 信息展示清楚。

## 3. 第三梯队：外企 / 出海 / 成熟产品加分

### 3.1 可访问性与国际化

需要补齐：

- 语义化 HTML
- aria-label / role
- 键盘导航
- 焦点管理
- 表单错误提示
- i18n 文案组织
- 日期、时区、数字、货币格式
- 文案长度变化导致布局问题

说明：

- 暗色模式归入 CSS / 设计系统 / 产品体验，不放在 a11y / i18n。

完成标准：

- 能让常见表单支持键盘操作和明确错误提示。
- 能解释 i18n 对布局、时间、数字格式的影响。

### 3.2 英语工程表达

目标：不是短期变成流利英语，而是能说清楚项目。

需要准备：

- 1 分钟英文自我介绍
- 2 分钟英文讲 QPilot
- 5 个英文技术问题回答
- 英文简历项目描述
- 常见英文会议表达：
  - I was responsible for...
  - The main challenge was...
  - We solved it by...
  - The trade-off was...
  - If I rebuilt it, I would...

完成标准：

- 能用英文讲清一个项目背景、职责、难点、方案、结果。
- 能读英文 JD，判断岗位核心要求。
- 能写出英文项目经历，不依赖机器翻译逐句拼接。

## 4. 贯穿式纪律

### 4.1 AI Coding 协作开发纪律

定位：贯穿式工作方法，不单独抢占大块学习时间。

需要做到：

- 能把需求拆成适合 AI 执行的小任务：背景、目标、约束、验收标准、相关文件
- 能给 AI 提供足够上下文：现有架构、代码风格、边界条件、不能改什么
- 能审查 AI 生成代码：状态流、类型、错误处理、性能、安全、测试、可维护性
- 能识别 AI 常见问题：过度抽象、乱改边界、遗漏边界条件、编造 API、破坏现有行为
- 能用 AI 做代码阅读、调试辅助、补测试、review
- 复杂改动先写验收标准，再让 AI 动手
- AI 每次改完必须自己复述：改了什么、为什么、风险是什么、怎么验证

不写死比例：

- 不再规定“核心代码必须自己写 60%-70%”。
- 真实标准是：判断、验收、排查必须在自己手里。
- 为防能力退化，每周保留至少 1-2 次不用 AI 的手写练习。

完成标准：

- 沉淀 5 个 AI coding prompt 模板：读代码、写功能、修 bug、补测试、做 review。
- 能展示一次 AI 协作开发记录：任务拆解、AI 输出、人工审查、测试验证、最终改动。
- 能回答“长期用 AI 如何避免能力退化”。

### 4.2 岗位筛选与职业边界

目标：筛选生活方式，不只筛选工作。

重点识别：

- 写着 AI，实际是不是普通后台页面
- 写着前端，实际是不是全栈救火
- 是否有值班、线上响应、强 oncall
- 是否重跨部门推进
- 是否要求算法 / 模型训练
- 是否是探索项目，没有明确产出

个人边界：

- 不接受频繁值班救火
- 不接受无补偿的工作时间之外响应
- 不喜欢重跨部门沟通
- 不适合纯算法研究和长期无产出探索
- 更喜欢功能、体验、及时反馈

投递规则：

- 优先投：AI 产品前端、AI 应用前端、复杂前端
- 谨慎投：平台稳定性、基础设施、ToB 交付、解决方案
- 过滤掉：强 oncall、工作时间外响应频繁、长期探索无产出的岗位

面试必问：

- 是否有 oncall？
- 线上事故是否要求非工作时间响应？
- 加班频率如何？
- 需求来源是产品明确给，还是研发自己跨部门推动？
- 团队是偏功能交付，还是偏平台稳定性？
- AI 项目是核心业务，还是试验性质？

完成标准：

- 每个 JD 用 5 分钟判断是否投递。
- 对每个岗位标注：匹配点、风险点、必须追问的问题。
- 不因为焦虑跳进明显冲突的岗位。

## 5. 12 周执行节奏

### 第 1-2 周：前端手感 + 状态基础

任务：

- JS / TS / CSS / React 基础复盘
- 不用 AI 写基础组件
- 复盘状态分层和竞态问题
- 建立 AI coding 使用纪律
- 整理 QPilot、guild_web、guild_mp 的 1 分钟介绍

产出：

- 小组件 demo
- 20 道手写题
- Chat / tool / diff / preview 状态草图
- 三个项目的 1 分钟版表达

### 第 3-4 周：AI 产品前端架构 + UX

任务：

- 设计 message、run、tool_call、file_change 数据模型
- 做 Chat 流式输出
- 做 tool call timeline
- 做 cancel / retry / error / confirm apply
- 写 AI 失败态和空态文案
- 顺手写半页系统设计笔记：数据模型、状态机、trade-off

产出：

- AI Chat 工作台 v1
- AI 产品状态文案表
- Agent run 状态机
- 系统设计笔记 1：Chat / tool call

### 第 5-6 周：AI 应用能力 + 安全

任务：

- 设计 prompt，固定输入输出格式
- 接入 mock tool calling 流程
- 做 partial JSON / structured output 解析
- 准备 20 条 golden cases
- 处理 Markdown sanitize、postMessage origin 校验
- 顺手写半页系统设计笔记：结构化流式解析与安全边界

产出：

- prompt / tool calling 设计说明
- AI 功能 golden cases
- 结构化流式解析 demo
- 安全检查清单
- 系统设计笔记 2：structured output / safety

### 第 7-8 周：Diff / Preview / 测试 / 性能

任务：

- 做文件 diff
- 做 iframe preview
- 补 mock SSE 和 2-3 个测试
- 做长消息或长日志滚动优化
- 用 React Profiler / Performance 面板做一次定位
- 顺手写半页系统设计笔记：diff / preview 状态同步

产出：

- AI Chat 工作台 v2
- 测试用例
- 性能优化复盘
- 系统设计笔记 3：diff / preview

### 第 9-10 周：最小后端 + 生产交付 + 问题排查

任务：

- 用不超过半周做最小 SSE 后端：`/api/chat`、mock tool calling、run id / request id 日志
- session / message / tool_call 可先用内存或轻量存储，不扩成完整后端项目
- 把 Demo 部署起来
- 写部署说明
- 模拟日志、错误上报或排查链路
- 写三类排查手册：页面打不开、AI 一直转圈、SSE 断线

产出：

- 最小 SSE 后端
- 可访问 Demo
- 部署说明
- 线上问题排查 checklist

### 第 11-12 周：系统设计 + 求职材料

任务：

- 串讲前面沉淀的系统设计笔记，整理成 5 道前端系统设计题
- 写 Demo 技术设计文档
- 简历重写
- 项目 1 分钟 / 3 分钟 / 8 分钟表达
- 英文自我介绍和英文 QPilot 项目介绍
- JD 筛选表

产出：

- 简历
- 面试故事库
- 系统设计题答案
- 英文项目表达
- 岗位筛选模板

## 6. 每周复盘问题

- 本周有没有至少一次不用 AI 写核心代码？
- 本周有没有复盘一次 AI 生成代码的风险和验证方式？
- 本周有没有推进 Demo 的一个可演示功能？
- 本周有没有补一个能在面试里讲出来的知识点？
- 本周有没有把一个项目故事讲得更像中级工程师？
- 本周有没有记录一个部署 / 监控 / 排查问题并补上？
- 本周有没有看 3 个 JD，并判断适不适合自己？

## 7. 三个月后的目标

3 个月后应达到：

- 能投 AI 产品前端 / AI 应用前端 / 复杂前端岗位。
- 能演示一个 AI Agent / AI Code Review 工作台 Demo。
- 能把 QPilot 讲成 AI 产品前端项目，而不是“我参与过一个 AI 项目”。
- 能把 guild_web / guild_mp 讲成复杂前端工程化项目。
- 能说明一个 AI 功能从 prompt、tool、模型输出、评估到失败兜底的完整链路。
- 能说明一个功能从开发、测试、部署、监控到排查的完整链路。
- 能回答 5 道前端系统设计题。
- 能说明自己如何使用 AI coding 提效，同时避免能力退化和代码风险。
- 能明确拒绝不符合职业边界的岗位。
- 能用英文讲清一个核心项目。
