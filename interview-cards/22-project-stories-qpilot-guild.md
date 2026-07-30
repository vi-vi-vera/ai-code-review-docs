# 项目故事库：QPilot / guild_web / guild_mp

## 使用场景

用于回答：

- 介绍一个你做过的复杂前端项目。
- 你做过哪些 AI Agent / 工程化 / 性能优化项目？
- 你的作品集 Demo 和真实项目经验有什么关系？
- 除了 Demo，你之前项目里最能体现复杂度的是什么？

表达原则：

- 先讲项目背景，再讲你解决的问题。
- 只说自己真实参与或能解释清楚的部分。
- 不把平台级能力全部包装成个人 owner。
- 没有指标就说“可补充指标”，不要编造数据。

## 1. QPilot Code Agent

### 60 秒版本

QPilot Code Agent 是一个企业级 AI 编程工作台。它的复杂点不只是 Chat，而是一次 Agent run 会同时牵动消息流、tool call、文件变化、预览和部署状态。

我实际参与比较多的是前端 Agent 体验和交付链路相关模块，包括 Git 操作面板、部署面板、预览链路、Skills 模块，也涉及 build-preview 预览部署代理、结构化日志和 trace 相关排查。这个项目范围很大，所以我不会说自己负责整个 QPilot 平台；更准确的是，我深度参与了一部分核心体验模块，并熟悉 Chat、SSE、ToolDetail、文件同步、Preview 之间怎么协作。

我现在做的 AI Code Review Workbench Demo，也是从这个经验里抽象出来的：用 Chat 承接输入和 assistant 回复，用 Tool Timeline 展示 AI 正在做什么，用 Diff Preview 展示代码结果，再用 `runId` 和 `run.status` 串起状态机、取消、失败、重试和 stale response 防护。

### 90 秒口述验收通过版

QPilot Code Agent 是一个企业级 AI 编程工作台。它的复杂点不只是 Chat，而是一次 Agent run 会同时牵动消息流、tool call、文件变化、预览和部署状态。

我实际参与比较多的是前端 Agent 体验和交付链路相关模块，包括 Git 操作面板、部署面板、预览链路、Skills 模块，也涉及 build-preview 预览部署代理、结构化日志和 trace 相关排查。这个项目范围很大，所以我不会说自己负责整个 QPilot 平台；更准确的是，我深度参与了一部分核心体验模块，并熟悉 Chat、SSE、ToolDetail、文件同步、Preview 之间怎么协作。

这里最核心的挑战是异步状态很多，而且用户需要知道 Agent 正在做什么、失败在哪里、能不能恢复。所以我后面做 AI Code Review Workbench Demo 时，就把这类经验抽象成 Chat、Tool Timeline、Diff Preview，用 `runId` 和 `run.status` 串起状态机、取消、失败、重试和 stale response 防护。这样既能展示 AI Agent 前端的核心体验，也能说明我对真实项目复杂度的理解。

### STAR 版本

背景：QPilot Code Agent 是企业级 AI 编程平台，用户通过自然语言驱动 Agent 分析代码、调用工具、修改文件、预览和部署。

问题：前端难点不是单个 Chat 组件，而是 Agent 执行过程很长，涉及消息流、工具调用、文件状态、预览状态和部署状态。如果状态边界不清楚，用户会不知道 AI 执行到哪一步，也很难在失败、取消、重试时收口。

职责：我深度参与前端 Agent 体验和交付链路相关模块，包括 Git 操作面板、部署面板、预览链路、Skills 模块、预览部署代理，以及结构化日志 / trace 相关排查。

方案：把 Agent 体验拆成几个相对独立的视图和状态边界：Chat 承接输入和 assistant message，ToolDetail / Timeline 展示工具过程，Preview 展示运行产物，Git/Deploy 面板承接交付动作。关键状态围绕一次 run 来组织，异步事件通过 id 归属，出错时用日志和 trace 串联排查。

难点：Agent 前端有大量异步和跨模块状态，SSE 事件、工具状态、文件同步、预览刷新可能不是同一节奏；另外预览和部署涉及高风险操作，需要让用户看到过程，并给出确认、失败、恢复路径。

结果：这段经验沉淀成我现在的作品集 Demo：AI Code Review Workbench。Demo 把真实项目中的共性抽象成 Chat、Tool Timeline、Diff Preview、run 状态机、SSE parser、安全确认和排查链路，能独立展示 AI 产品型前端的关键能力。

### 技术亮点

- Agent UI 状态拆分：Chat、Tool、File、Preview、Deploy 不混在一个组件里。
- SSE / stream 意识：理解流式事件、chunk、done/error/cancel 的收口。
- Preview 链路：关注 iframe、刷新、失败、postMessage、安全边界。
- 交付动作：Git / Deploy 面板需要确认、状态反馈和失败恢复。
- 可观测性：用结构化日志、request id、trace 思路定位异步链路问题。

### 边界说法

可以说：

- 我深度参与了前端 Agent 体验和交付链路相关模块。
- 我熟悉 Chat / SSE / ToolDetail / file sync / Preview 的协作方式。
- 我的 Demo 是从真实 Agent 工作台经验中抽象出来的。

不要说：

- 不要说整个 QPilot 平台都是我负责。
- 不要把 Claude Agent SDK、MCP、沙箱调度、Redis/DB、全链路观测都说成个人 owner。
- 不要编造上线指标、性能收益或事故编号。

## 2. guild_web

### 60 秒版本

guild_web 是腾讯频道前端总仓，使用 Vue 3、Nuxt 3、TypeScript、Pinia、Vite，工程上用 pnpm workspaces + lerna 管 6 个业务应用和 11 个公共包，覆盖 PC Web、移动 H5、Electron、QQ 浏览器内嵌、长贴编辑器等多个宿主。

这个项目最适合用来讲复杂前端工程化：一份业务能力要在多宿主复用，公共能力需要沉淀到 packages；SSR/CSR、manualChunks、富文本、实时音视频、可观测和 CI 都要协同。面试里我不会把它包装成 AI 项目，而会把它作为工程化、多端复用、性能分包和可观测的项目故事。

### 60 秒口述验收通过版

guild_web 是腾讯频道 Web 平台的前端总仓，里面有多个业务应用和公共包，覆盖 PC Web、移动 H5、Electron、QQ 浏览器内嵌等宿主。它的复杂点不是单个页面，而是多应用、多宿主、多公共包一起演进。

这类项目最容易出现几个问题：依赖不一致、公共组件重复实现、宿主能力散落、构建产物变大、线上问题不好排查。所以工程上会用 pnpm workspaces 管依赖，用 lerna independent 管公共包发布；公共能力沉淀到 packages，宿主差异通过 adapter 或 composable 隔离；性能上结合 Nuxt SSR/CSR 和 rollup manualChunks 做分包；稳定性上接 Aegis、Datong、OpenTelemetry 这类观测链路。

这个项目主要体现的是我的大型前端工程理解：怎么做包边界、宿主适配、构建优化、监控排查和团队协作规范。它和我的 AI Code Review Workbench Demo 是互补的，一个证明 AI 产品前端闭环，一个证明复杂工程化经验。

### STAR 版本

背景：guild_web 是腾讯频道 Web 平台总仓，承载多个业务应用和公共包，不同宿主包括 PC Web、H5、Electron、QQ 浏览器内嵌等。

问题：多应用、多宿主、多公共包容易出现依赖不一致、宿主能力散落、公共组件重复实现、构建产物过大、线上问题难排查等问题。

职责：围绕业务开发和工程化协作，理解并参与多宿主页面、公共包、组件复用、性能分包、可观测和 CI 约束下的前端开发。

方案：工程上用 pnpm workspaces 管依赖、lerna independent 管发布；公共能力沉淀到 packages，宿主差异通过 adapter/composable 层隔离；性能上结合 Nuxt SSR/CSR 和 rollup manualChunks 做分包；稳定性上接 Aegis、Datong、OpenTelemetry 等观测链路。

难点：这个项目不是一个单页应用，而是多业务、多宿主、多包共存。设计边界时既要避免所有业务复制代码，也不能为了抽象而让业务开发变慢。

结果：这个项目故事能体现我对大型前端工程的理解：包边界、构建策略、宿主适配、性能优化、监控排查和团队协作规范。

### 技术亮点

- Monorepo 治理：pnpm workspaces、workspace 协议、lerna independent。
- 多宿主适配：PC Web、H5、Electron、QQ 浏览器等差异收敛。
- Nuxt SSR/CSR：根据宿主和部署条件选择渲染模式。
- 分包性能：manualChunks、vendor stable/guild 分层、长缓存。
- 可观测性：Aegis / Datong / OpenTelemetry 分别覆盖错误、业务、链路。

### 边界说法

可以说：

- guild_web 是我工程化和复杂前端项目经验的证据。
- 我能讲清多宿主、多公共包、SSR/CSR、分包和监控的取舍。
- 它补充了 AI Demo 之外的大型前端工程能力。

不要说：

- 不要把所有性能指标都说成自己单独完成。
- 不要把整个 Monorepo 治理说成个人从零主导。
- 不要把 guild_web 硬包装成 AI Agent 项目。

## 3. guild_mp

### 60 秒版本

guild_mp 是 QQ 频道微信小程序端，用原生小程序 + TypeScript + mini-stores 搭建，整体是 1 个主包、16 个业务分包，再加 pkg-pb / pkg-worker 两个工具分包。它承载频道浏览、Feed、讨论组 IM、频道管理、AI 问问等场景。

这个项目最适合讲小程序工程化和性能：微信主包 2M 是硬约束，所以主包只保留核心 tab 和壳子，业务能力进入分包；高频路径通过 preloadRule 预加载；跨分包调用用 `requireAsyncModule` 和 moduleRegistry 做类型安全；Feed 详情用预数据和 computed 收敛 setData。

### 60 秒口述验收通过版

guild_mp 是 QQ 频道微信小程序端，用原生小程序 + TypeScript + mini-stores 搭建，整体是 1 个主包、16 个业务分包，再加 pkg-pb / pkg-worker 两个工具分包。它承载频道浏览、Feed、讨论组 IM、频道管理、AI 问问等场景。

这个项目最大的约束是微信小程序主包 2M 红线，同时业务又很复杂，不能把所有能力都塞进主包。所以主包只保留核心 tab 和基础壳子，业务按域拆到分包；protobuf 编解码、worker 这类重能力放到工具分包；高频路径通过 preloadRule 预加载，平衡首屏和二次跳转体验。

我参与比较多的是 Feed 预数据加速、邮箱登录功能闭环、AI 应用卡链接分发，以及相关 CR 修复和监控埋点。这个项目主要体现的是移动端性能和小程序工程化能力：包体积治理、分包加载、类型安全懒加载、Feed 首屏体验和 setData 渲染优化。

### STAR 版本

背景：guild_mp 是 QQ 频道的小程序端，既有内容社区，又有 IM、管理、AI 问问等复杂场景，但微信小程序主包存在 2M 体积红线。

问题：如果业务能力都塞进主包，首屏包体会快速超限；如果全部按需分包，二次跳转体验又会变差，跨分包调用还容易丢类型。

职责：参与 Feed 预数据加速、邮箱登录功能闭环、AI 应用卡链接分发，以及围绕这些需求的 CR 修复、监控埋点和规则沉淀。

方案：主包只放核心 tab 和 tabBar，业务按域拆成 16 个分包，protobuf 编解码和 worker 类重能力放工具分包；高频分包用 preloadRule 预热；跨分包调用通过 moduleRegistry 把字符串 key 映射成 TypeScript 类型；Feed 列表到详情页用预取和 PreDataStore 提前准备数据，减少白屏和 setData 抖动。

难点：小程序性能优化不是单点 memo，而是包体积、加载时序、跨包调用、setData 次数、失败兜底一起考虑；同时还要保持业务开发体验，不能让每次新增页面都踩主包红线。

结果：这个项目故事能体现我对移动端前端约束的理解：主包治理、分包策略、预加载、类型安全懒加载、Feed 首屏体验和监控兜底。

### 技术亮点

- 主包 2M 红线：主包只放 tab 壳和高频基础能力。
- 16 分包：按业务域拆分，重工具进入 pkg-pb / pkg-worker。
- preloadRule：对高频路径做预加载，平衡首屏和二跳体验。
- 类型安全懒加载：`requireAsyncModule` + moduleRegistry。
- Feed 预数据：点击意图预取、PreDataStore、减少详情页白屏。
- 小程序渲染性能：miniprogram-computed 收敛 setData。

### 边界说法

可以说：

- guild_mp 是我移动端和小程序工程化能力的证据。
- 我可以重点讲 Feed 预数据、邮箱登录、AI 应用卡、CR 修复和规则沉淀。
- 我理解主包 2M、分包、preloadRule、类型安全懒加载的取舍。

不要说：

- 不要说所有 16 个分包都是自己设计。
- 不要编造主包体积、白屏时间、命中率等指标。
- 不要把小程序分包说成和 Web 代码分包完全一样。

## 4. 和 AI Code Review Workbench Demo 的组合打法

如果面试官问“你这个 Demo 和过往项目有什么关系”，可以这样回答：

> 我的 Demo 不是凭空做的，它把几个真实项目经验抽象到一个更聚焦的 AI 产品型前端里。QPilot 给了我 Agent 工作台的体验经验：Chat、tool call、preview、deploy、日志排查。guild_web 给了我大型前端工程化经验：monorepo、多宿主、SSR/CSR、分包和可观测。guild_mp 给了我移动端性能和工程约束经验：主包红线、分包、预加载、类型安全懒加载和 Feed 预数据。
>
> 所以 Demo 负责展示 AI 产品前端的核心闭环，真实项目故事负责证明我不是只会做一个玩具页面，而是理解复杂业务、工程边界和线上问题。

## 5. 面试选择策略

按岗位选择故事：

- AI 产品前端 / Agent 前端：先讲 QPilot，再讲 AI Code Review Workbench Demo。
- 前端工程化 / 平台型前端：先讲 guild_web，再补 Demo 的系统设计。
- 移动端 / 小程序 / 性能：先讲 guild_mp，再补 Feed 预数据和主包分包。
- React 岗：Demo + QPilot。
- Vue / Nuxt 岗：guild_web。
- 小程序岗：guild_mp。

## 6. 自测题

1. QPilot 里你个人负责和熟悉但不主责的边界是什么？
2. QPilot 和 AI Code Review Workbench Demo 的关系是什么？
3. guild_web 的复杂度为什么不是“页面多”这么简单？
4. guild_web 里 pnpm workspaces 和 lerna 各自解决什么问题？
5. guild_mp 为什么要拆 16 个分包？
6. preloadRule 为什么不能无限预加载？
7. `requireAsyncModule` 为什么需要类型安全封装？
8. 如果面试官追问指标，你没有可公开数据时怎么回答？
