# English Self Introduction

## 使用场景

用于英文面试开场，或中文面试中突然要求 “Please introduce yourself in English”。

目标：

- 先能自然开口。
- 不追求复杂句式。
- 不把英文准备扩成完整英语专项。
- 能自然引出 AI Code Review Workbench Demo 和 QPilot 项目故事。

## 30 秒版本

> Hi, I am a frontend engineer focusing on AI product frontend and complex web applications. I mainly work with React, TypeScript, state modeling, streaming UI, and engineering workflows.
>
> Recently, I built an AI Code Review Workbench as a portfolio demo. It shows a run-based AI workflow with streaming chat, tool timeline, structured findings, file diff, preview, cancel, retry, and troubleshooting support.
>
> I also have project experience in AI agent tooling and large-scale frontend engineering, including QPilot Code Agent, guild_web, and guild_mp.

## 30 秒口述验收通过版

> Hi, I’m a frontend engineer focusing on AI product frontend and complex web applications. I mainly work with React, TypeScript, state modeling, streaming UI, and frontend engineering.
>
> Recently, I built an AI Code Review Workbench as a portfolio demo. It shows a run-based AI workflow with streaming chat, tool timeline, structured findings, file diff and preview, as well as cancel, retry, and troubleshooting support.
>
> I also have related project experience in AI agent tooling and large-scale frontend engineering, including QPilot Code Agent, guild_web, and guild_mp.

## 60 秒版本

> Hi, I am a frontend engineer focusing on AI product frontend and complex web applications. My core strengths are React and TypeScript, state modeling, streaming interaction, user-facing AI workflows, and frontend engineering.
>
> Recently, I built an AI Code Review Workbench as a portfolio demo. The goal is not to build a full IDE, but to demonstrate the core frontend loop of an AI agent product. A user submits a review request, the system creates a run, streams assistant messages and tool status through SSE, shows structured findings, file diffs and preview, and supports cancel, retry, apply and reject.
>
> I also have related project experience from QPilot Code Agent, where I worked on frontend agent experience and delivery-related modules such as Git panels, deploy panels, preview flows, Skills, build-preview, and logging or trace-related debugging. So my demo is not isolated; it is an abstraction of real AI agent frontend problems.

## 90 秒版本

> Hi, I am a frontend engineer focusing on AI product frontend and complex web applications. My core skills are React, TypeScript, state modeling, streaming UI, frontend engineering, and debugging complex user flows.
>
> Recently, I built an AI Code Review Workbench as a portfolio demo. The goal is not to build a full IDE or a production backend. The goal is to demonstrate the core loop of an AI agent product frontend. A user submits a code review request, the system creates a run, streams assistant messages and tool status through SSE, shows structured findings, file diffs and preview, and supports cancel, retry, apply and reject.
>
> The most important part of this demo is state consistency. I use Run as the central entity. Messages, tool calls and file changes belong to a run, while preview state is managed separately. Every stream event carries a run id, so the frontend can avoid stale events after cancel or retry.
>
> I also have related project experience from QPilot Code Agent. I worked more on frontend agent experience and delivery-related modules, including Git panels, deploy panels, preview flows, Skills, build-preview, and logging or trace-related debugging. I would not say I owned the whole platform, but I understand how chat, SSE, tool details, file sync and preview work together in an agent product.
>
> I am looking for frontend roles where I can work on AI products, developer tools, complex frontend state, streaming user experience, and reliable engineering systems.

## 中文意图拆解

### 第一句：我是谁

英文：

> I am a frontend engineer focusing on AI product frontend and complex web applications.

中文意图：

> 我是前端工程师，方向是 AI 产品前端和复杂 Web 应用。

### 第二句：我的能力关键词

英文：

> My core skills are React, TypeScript, state modeling, streaming UI, frontend engineering, and debugging complex user flows.

中文意图：

> 我会 React/TS、状态建模、流式 UI、工程化和复杂流程排查。

### 第三段：Demo

英文关键词：

- portfolio demo
- AI agent product frontend
- run
- SSE
- streaming messages
- tool status
- file diffs
- cancel / retry / apply / reject

中文意图：

> 我有一个可演示 Demo，证明我不是只会讲概念。

### 第四段：真实项目

英文关键词：

- related project experience
- QPilot Code Agent
- frontend agent experience
- delivery-related modules
- not the whole platform
- understand how the workflow fits together

中文意图：

> 我有真实项目经验，但会守住个人职责边界。

## 面试官可能追问

### Can you briefly explain your demo?

> Sure. It is an AI Code Review Workbench. A user submits a review request, the backend streams assistant messages and tool status through SSE, and the frontend updates Chat, Tool Timeline, Diff Preview and structured findings by run id. The demo focuses on streaming UX, state consistency, safety confirmation, and troubleshooting.

### Why are you interested in AI product frontend?

> Because AI products make frontend problems more interesting. The UI is not just displaying static data. It has to handle streaming output, tool execution, long-running tasks, cancellation, retries, unsafe model output, and user confirmation. I like this mix of product thinking, state modeling and engineering reliability.

### What was your role in QPilot?

> I worked more on frontend agent experience and delivery-related modules, such as Git panels, deploy panels, preview flows, Skills, build-preview, and logging or trace-related debugging. I would not describe myself as the owner of the whole platform, but I understand the main agent workflow and how chat, SSE, tool details, file sync and preview work together.

### Is your demo production ready?

> Not directly. It is a portfolio demo. It uses mock data and a minimal Node SSE backend to prove the core loop. For production, I would add database persistence, project permissions, event buffering, a real sandbox, rate limiting, monitoring and deployment configuration.

## 不建议说法

不要说：

- I am an AI engineer.
- I owned the whole QPilot platform.
- My demo is production ready.
- I built a complete IDE.
- I am very good at everything.

更稳的说法：

- I focus on AI product frontend.
- I worked on frontend agent experience and delivery-related modules.
- The demo proves the core loop, not the full production system.
- My strength is connecting product workflow, frontend state, streaming protocols and debugging.

## 练习方法

1. 先背 30 秒版本。
2. 再练 60 秒版本。
3. 90 秒版本只在面试官明确给时间时使用。
4. 不要逐字翻译中文稿。
5. 每句都说慢一点，优先清楚，不追求复杂。
