# English QPilot Project Story

## 使用场景

用于英文面试中回答：

- Can you introduce one project you worked on?
- Can you talk about your AI agent experience?
- What did you do in QPilot?
- How is your demo related to your real project experience?

目标：

- 2 分钟内讲清项目、挑战、职责、方案和收获。
- 不把整个 QPilot 平台包装成个人 owner。
- 自然连接到 AI Code Review Workbench Demo。

## 60 秒版本

> QPilot Code Agent is an enterprise AI coding workspace. Its frontend complexity is not just a chat interface. One agent run can involve streaming messages, tool calls, file changes, preview, deployment status, and debugging information.
>
> My work was mainly around frontend agent experience and delivery-related modules, including Git panels, deploy panels, preview flows, Skills, build-preview, and logging or trace-related debugging. I would not say I owned the whole platform, but I worked on several core experience modules and I understand how chat, SSE, tool details, file sync and preview work together.
>
> This experience also influenced my AI Code Review Workbench demo. In the demo, I abstracted the same type of problems into Chat, Tool Timeline and Diff Preview, and used run id and run status to handle cancellation, retry, failure and stale response protection.

## 2 分钟版本

> QPilot Code Agent is an enterprise AI coding workspace. It is used for AI-assisted frontend development, where users can describe a requirement or provide a design, and the agent helps generate, preview and deliver frontend code.
>
> The frontend challenge is not just building a chat UI. One agent run can involve many moving parts: streaming assistant messages, tool calls, file changes, preview status, Git operations, deployment status, and debugging information. If the state boundaries are not clear, users cannot tell what the agent is doing, where it failed, or how to recover.
>
> My work was mainly around frontend agent experience and delivery-related modules. I worked on areas such as Git panels, deploy panels, preview flows, Skills, build-preview, and logging or trace-related debugging. I would not describe myself as the owner of the whole QPilot platform, because the platform includes many backend and infrastructure parts. A more accurate description is that I worked deeply on several frontend experience modules, and I understand how chat, SSE, tool details, file sync and preview work together in an agent product.
>
> The main lesson I learned is that AI agent frontend needs explicit state modeling. The UI should not only show generated text; it should also show tool progress, file changes, preview state, failure state and recovery actions. This experience directly influenced my AI Code Review Workbench demo. In that demo, I use Chat for the conversation, Tool Timeline for process visibility, Diff Preview for file-level results, and run id plus run status to handle cancellation, retry, failure and stale response protection.
>
> So QPilot gives me real project context, and the demo shows how I can extract those ideas into a focused, explainable AI product frontend.

## 2 分钟口述验收通过版

> QPilot Code Agent is an enterprise AI coding workspace. It is used for AI-assisted frontend development, where users can describe a requirement or provide a design, and the agent helps generate, preview and deliver frontend code.
>
> The frontend challenge is not just building a chat UI. One agent run can involve many moving parts: streaming assistant messages, tool calls, file changes, preview status, Git operations, deployment status, and debugging information. If the state boundaries are not clear, users cannot tell what the agent is doing, where it failed, or how to recover.
>
> My work was mainly around frontend agent experience and delivery-related modules. I worked on areas such as Git panels, deploy panels, preview flows, Skills, build-preview, and logging or trace-related debugging. I would not describe myself as the owner of the whole QPilot platform, because the platform includes many backend and infrastructure parts. A more accurate description is that I was deeply involved in several frontend experience modules, and I understand how chat, SSE, tool details, file sync and preview work together in an agent product.
>
> The main lesson I learned is that AI agent frontend needs explicit state modeling. The UI should not only show generated text; it should also show tool progress, file changes, preview state, failure state and recovery actions. This experience directly influenced my AI Code Review Workbench demo. In that demo, I use Chat for the conversation, Tool Timeline for process visibility, Diff Preview for file-level results, and run id plus run status to handle cancellation, retry, failure and stale response protection.
>
> So QPilot gives me real project context, and the demo shows how I can extract those ideas into a focused, explainable AI product frontend.

## 中文意图拆解

### Project

英文：

> QPilot Code Agent is an enterprise AI coding workspace.

中文意图：

> QPilot 是企业级 AI 编程工作台。

### Challenge

英文：

> The frontend challenge is not just building a chat UI. One agent run can involve many moving parts.

中文意图：

> 难点不是 Chat，而是一次 Agent run 会牵动很多状态。

### My role

英文：

> My work was mainly around frontend agent experience and delivery-related modules.

中文意图：

> 我的职责在前端 Agent 体验和交付链路，不是整个平台 owner。

### Solution / Lesson

英文：

> AI agent frontend needs explicit state modeling.

中文意图：

> AI Agent 前端需要显式状态建模和过程可见。

### Outcome

英文：

> This experience directly influenced my AI Code Review Workbench demo.

中文意图：

> Demo 是从真实项目经验中抽象出来的。

## 边界表达

如果被问：

> Did you own the whole QPilot platform?

回答：

> No, I would not describe it that way. QPilot is a large platform with backend, sandbox, agent execution, deployment and observability parts. My work was mainly on frontend agent experience and delivery-related modules. But because these modules are on the main agent workflow, I understand how the frontend pieces connect with the overall system.

如果被问：

> What exactly did you work on?

回答：

> I worked more on Git panels, deploy panels, preview flows, Skills, build-preview, and logging or trace-related debugging. These areas are close to the agent delivery flow, so they helped me understand how chat, tool calls, file changes and preview state work together.

如果被问：

> How is this related to your portfolio demo?

回答：

> My demo is a smaller and more focused abstraction of the same kind of frontend problems. It uses Chat, Tool Timeline and Diff Preview to show streaming output, tool progress, file changes and state consistency in an AI agent workflow.

## 不建议说法

不要说：

- I owned QPilot.
- I built the whole platform.
- I designed the whole backend architecture.
- I built the full sandbox system.
- QPilot and my demo are the same project.

更稳的说法：

- I worked on frontend agent experience and delivery-related modules.
- I understand how the main agent workflow fits together.
- My demo abstracts the same type of frontend problems into a focused portfolio project.

## 练习方法

1. 先练 60 秒版本，保证能自然说完。
2. 再练 2 分钟版本，重点说慢。
3. “I would not say I owned the whole platform” 这句要能自然说出来。
4. 每次结尾都要回到 Demo：real project context + focused demo.
