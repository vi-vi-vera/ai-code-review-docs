# JD 5 分钟筛选模板

## 使用场景

用于快速判断一条 JD 是否值得投递，以及简历和面试应该突出哪类证据。

目标岗位主线：

- AI 产品型前端工程师
- AI 应用全栈偏前端工程师

加分方向：

- 复杂前端
- 前端工程化

## 1. 先看岗位类型

### 强匹配

看到这些关键词，优先考虑：

- AI Chat
- AI Agent
- Copilot
- workflow
- tool calling
- prompt / LLM application
- streaming / SSE
- code review / coding agent
- 文件 diff / preview / sandbox
- React 复杂状态
- 前端工程化 + AI 应用

简历重点：

- AI Code Review Workbench Demo
- QPilot Code Agent
- 状态机 / SSE / Tool Timeline / Diff Preview

### 中匹配

看到这些关键词，可以投，但要看职责比例：

- 中后台复杂前端
- 低代码 / 搭建平台
- 可视化编辑器
- monorepo / 工程化
- 性能优化
- 可观测性

简历重点：

- guild_web / guild_mp
- QPilot 的复杂 Agent 页面经验
- Demo 作为 AI 加分项

### 低匹配

谨慎投递：

- 纯 UI 切图
- 纯活动页
- 纯后台 CRUD
- 只要求 Vue 页面开发但无复杂状态
- 只写组件库但不涉及业务复杂度

简历重点：

- 只有在公司或岗位很好时才投。
- 不要为这类岗位重写主线简历。

### 不建议投

默认跳过：

- 纯后端
- 算法训练 / 模型微调 / Transformer 研究
- 数据工程 / 数仓
- 测试开发为主
- 运维 / SRE 为主
- 完整权限平台 / SSO / 微服务后端专项

原因：

- 不能直接转化为当前 Demo 增量。
- 会偏离 AI 产品型前端主线。

## 2. 5 分钟打分表

| 维度 | 判断问题 | 分数 |
|---|---|---|
| AI 应用相关 | 是否明确做 AI Chat / Agent / LLM 应用？ | 0-3 |
| 前端主责 | 前端职责是否是岗位核心，而不是附属？ | 0-3 |
| 复杂状态 | 是否涉及 streaming、workflow、tool、编辑器、diff、preview？ | 0-2 |
| 工程化加分 | 是否涉及 monorepo、性能、稳定性、可观测性？ | 0-1 |
| 背景匹配 | QPilot / Demo / guild 项目是否能自然对应？ | 0-1 |

结论：

- 8-10 分：优先投，定制简历。
- 6-7 分：可以投，轻量调整简历。
- 4-5 分：看公司和机会成本。
- 0-3 分：默认不投。

## 3. 风险信号

看到这些描述要警惕：

- “熟悉模型训练、微调、推理优化”是核心职责。
- “负责完整后端系统设计、数据库、队列、权限平台”是核心职责。
- “像素级还原 UI、活动页、营销页”占主要篇幅。
- “前端只是配合算法或后端展示结果”。
- “需要长期 oncall 基础设施，但没有 AI 产品前端场景”。
- “英语要求很高但技术主线不匹配”。

处理方式：

- 不为了这类 JD 开新学习线。
- 不把后端补成专项。
- 不把英语备考化。

## 4. 简历证据选择

### AI Agent / Copilot / LLM 应用 JD

优先讲：

- AI Code Review Workbench
- QPilot Code Agent
- SSE / streaming
- run 状态机
- Tool Timeline
- Diff Preview
- stale response 防护

### 复杂前端 / 中后台 JD

优先讲：

- QPilot Agent 页面拆分
- guild_web
- monorepo / SSR / CSR
- 状态建模
- 性能与工程化

### 小程序 / 移动端 JD

优先讲：

- guild_mp
- 分包
- preloadRule
- Feed 预取
- Aegis 监控

### 轻全栈偏前端 JD

优先讲：

- AI Code Review Workbench 的 run / SSE 设计
- feed-ai-rankings 的轻后端经验
- 实体模型、错误码、日志字段、Redis 使用场景口述

注意：

- 不把 QPilot 项目具备能力包装成全部个人负责。
- 不编造指标。
- 没有证据的上线结果标记为待补充。

## 5. 投递结论模板

```text
JD 名称：
公司：
岗位类型：
匹配分：

匹配原因：
- 
- 
- 

风险点：
- 
- 

简历主打证据：
- 
- 
- 

结论：
优先投 / 可投 / 观望 / 不投
```

## 6. 一句话原则

优先投能让你讲清这条线的岗位：

> AI Agent 产品前端，复杂状态，流式交互，工具过程可视化，工程化稳定性。

不能服务这条线的 JD，不要为它改学习路线。

## 7. 第 12 周 v2：投递前筛选表

第 12 周筛选 JD 时，不只判断“投不投”，还要决定：

- 简历主标题怎么贴近岗位。
- 面试开场主打 Demo 还是项目故事。
- 面试卡包优先复习哪一层。
- 缺口是否值得临时补材料。

### 7.1 岗位类型快速归类

| 类型 | 关键词 | 匹配度 | 主打材料 |
|---|---|---|---|
| AI Agent 产品前端 | AI Agent、Copilot、Chat、LLM app、tool calling、workflow、streaming | 高 | Demo + QPilot + 21/09/11/14/16/20 |
| AI 应用全栈偏前端 | SSE、Node、LLM API、tool、observability、debugging | 高 | Demo + 19/20 + QPilot |
| 开发者工具 / 代码平台 | code review、diff、preview、sandbox、IDE、editor | 高 | Demo + 17 + QPilot |
| 复杂 React 前端 | React、TypeScript、状态管理、中后台复杂页面 | 中高 | Demo + 01/02/04/05/09 |
| 前端工程化平台 | Monorepo、CI、构建、性能、可观测、平台化 | 中 | guild_web + Demo 系统设计 |
| 小程序 / 移动端性能 | 小程序、分包、预加载、包体积、Feed、setData | 中 | guild_mp + 性能卡 |
| 普通业务前端 | CRUD、页面开发、组件开发、活动页 | 低到中 | 看公司，不为它改主线 |
| 纯后端 / 算法 / 运维 | 模型训练、微服务、数据库、SRE、数仓 | 低 | 默认不投 |

### 7.2 10 分打分规则 v2

| 维度 | 判断问题 | 分数 |
|---|---|---|
| AI 产品相关 | 是否明确做 AI Chat / Agent / LLM 应用 / Copilot？ | 0-3 |
| 前端主责 | 前端是否是核心职责，而不是展示层附属？ | 0-2 |
| 复杂状态与流式 | 是否涉及 SSE/WebSocket、workflow、tool、diff、preview、编辑器？ | 0-2 |
| 现有证据匹配 | Demo / QPilot / guild_web / guild_mp 是否能自然对应？ | 0-2 |
| 成长收益 | 岗位是否能继续强化 AI 产品型前端主线？ | 0-1 |

结论：

- 8-10 分：优先投，简历和开场都定制。
- 6-7 分：可投，轻量调整主打故事。
- 4-5 分：观望，除非公司或团队很值得。
- 0-3 分：不投，不为它开新学习线。

### 7.3 一票否决信号

看到这些要谨慎：

- 核心职责是模型训练、微调、推理性能优化。
- 核心职责是完整后端平台、数据库、队列、权限系统。
- 前端只是算法结果展示，没有复杂产品交互。
- 主要工作是活动页、像素级还原、视觉动效。
- 明确要求多年生产级 AI Agent owner，且不接受作品集 Demo。
- 岗位要求和你的主线无关，但准备成本很高。

面试原则：

> 不要为了单个 JD 把路线从 AI 产品型前端改成后端、算法或纯视觉。

### 7.4 主打材料选择

#### AI Agent / Copilot JD

主打：

- AI Code Review Workbench Demo。
- QPilot Code Agent。
- 第 21 系统设计卡。
- 第 09 状态机卡。
- 第 11 SSE 卡。
- 第 14 Tool Timeline 卡。
- 第 16 安全确认卡。

一句话定位：

> 我会主打 AI Agent 前端的闭环能力：流式输出、工具过程可见、状态一致性、文件变更确认、安全边界和排查。

#### 开发者工具 / 代码平台 JD

主打：

- Demo 的 Diff Preview。
- FileChange / ReviewFinding / PreviewState。
- 第 17 Diff / Preview 卡。
- QPilot Preview / Git / Deploy 项目故事。

一句话定位：

> 我会主打代码产物前端：文件变更建模、diff、preview、apply/reject、postMessage 安全和状态同步。

#### 复杂 React / TS JD

主打：

- Demo 三栏骨架。
- Run 顶层状态。
- TypeScript 建模。
- 状态机和派生状态。

一句话定位：

> 我会主打复杂页面和状态建模：组件边界、状态归属、显式状态机、异步竞态和 TS 实体设计。

#### 工程化 / Vue / Nuxt JD

主打：

- guild_web 项目故事。
- Monorepo、Nuxt SSR/CSR、多宿主、manualChunks、可观测。
- Demo 系统设计作为 AI 加分项。

一句话定位：

> 我会主打大型前端工程经验，再用 AI Demo 证明我也能把复杂工程能力迁移到 AI 产品前端。

#### 小程序 / 移动端 JD

主打：

- guild_mp 项目故事。
- 主包 2M、16 分包、preloadRule、requireAsyncModule、Feed 预数据。

一句话定位：

> 我会主打移动端性能和小程序工程化：包体积治理、分包加载、预加载、类型安全懒加载和 Feed 首屏体验。

### 7.5 可复制记录模板

```text
JD 名称：
公司：
岗位链接：
岗位类型：
匹配分：
结论：优先投 / 可投 / 观望 / 不投

高匹配关键词：
- 
- 
- 

风险信号：
- 
- 

主打材料：
- Demo / QPilot / guild_web / guild_mp：
- 必背卡：
- 岗位触发卡：

简历需要调整：
- 
- 

面试开场主线：
> 

缺口与处理：
- 缺口：
- 是否值得补：
- 最小补法：

最终动作：
- 今日投递 / 暂存 / 放弃
```

### 7.6 三个示例判断

#### 示例 A：AI Agent 前端工程师

关键词：

- AI Agent。
- React + TypeScript。
- SSE / streaming。
- tool calling。
- workflow。

判断：

- 匹配分：9-10。
- 结论：优先投。
- 主打：Demo + QPilot。
- 必背：21、09、11、14、16、20、22。

#### 示例 B：Vue 工程化平台前端

关键词：

- Vue / Nuxt。
- Monorepo。
- CI/CD。
- 性能优化。
- 可观测。

判断：

- 匹配分：6-7。
- 结论：可投。
- 主打：guild_web。
- Demo 作为 AI 产品能力加分项。

#### 示例 C：大模型算法工程师

关键词：

- 模型训练。
- SFT / RLHF。
- 推理优化。
- Python / CUDA。

判断：

- 匹配分：0-2。
- 结论：不投。
- 原因：偏算法训练，和当前 AI 产品型前端主线不一致。

## 8. 第 12 周投递前检查

筛完 JD 后，投递前问自己 5 个问题：

1. 这个岗位能不能自然讲 AI Code Review Workbench？
2. 这个岗位能不能自然讲 QPilot？
3. 如果不讲 AI Demo，guild_web 或 guild_mp 是否能撑住？
4. JD 的核心职责有没有偏到后端/算法/视觉？
5. 这次投递需要补的材料是否能在 30 分钟内完成？

如果第 5 题答案是否，通常不要为它打乱当前节奏。
