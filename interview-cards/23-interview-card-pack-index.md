# 面试卡包索引：第 12 周投递版

## 使用方式

这份索引用于投递前 1-2 天快速复习。

不要从头到尾平均背所有卡。按四层复习：

1. 必背主线：任何 AI 产品前端岗位都要会。
2. 岗位触发：看 JD 决定重点。
3. 追问补充：面试官深挖时用。
4. 只读材料：知道有，不硬背。

## 第一层：必背主线

这些卡必须能在不开文档的情况下讲出 60 秒版本。

| 优先级 | 卡片 | 必背原因 | 口述目标 |
|---|---|---|---|
| P0 | [21 AI Code Review Workbench System Design](./21-ai-code-review-workbench-system-design.md) | 总系统设计主线 | 5 分钟讲清目标、模型、状态、协议、安全、性能、排查 |
| P0 | [22 项目故事库：QPilot / guild_web / guild_mp](./22-project-stories-qpilot-guild.md) | 真实项目证据 | QPilot 90 秒、guild_web 60 秒、guild_mp 60 秒 |
| P0 | [09 状态机与 Stale Response 防护](./09-state-machine-and-stale-response.md) | AI 前端异步状态核心 | 讲清 cancel/retry/failed/done 和旧响应防护 |
| P0 | [11 SSE / 流式 Chat / AbortController](./11-sse-streaming-chat-abort.md) | 流式体验核心 | 讲清 streaming message、stop、error、AbortController |
| P0 | [14 Tool Timeline 与 AI 产品 UX](./14-tool-timeline-ai-product-ux.md) | AI 过程透明和用户掌控感 | 讲清为什么不能只显示 spinner，failed/skipped 区别 |
| P0 | [16 LLM Output Safety / Confirmation](./16-llm-output-safety-and-confirmation.md) | AI 输出安全核心 | 讲清 sanitize、XSS、敏感操作确认和后端权限 |
| P0 | [20 Production Debugging](./20-production-debugging.md) | 线上排查能力 | 讲清 AI 一直转圈、SSE 断线、requestId/runId |

## 第二层：岗位触发

这些卡看 JD 决定是否重点复习。

### React / TypeScript / 复杂页面

适合 JD：

- React + TypeScript。
- 中后台复杂页面。
- 状态管理。
- 组件设计。

复习卡：

- [01 复杂 React 页面如何拆分](./01-complex-react-page-split.md)
- [02 Agent Run 顶层状态与 Message 状态上移](./02-agent-run-state-and-message-state.md)
- [04 React Hooks 与 Effect 边界](./04-react-hooks-effect-boundary.md)
- [05 TypeScript 数据建模](./05-typescript-data-modeling.md)
- [12 第 1-2 周知识点面试版](./12-week1-week2-interview-knowledge-map.md)

口述目标：

> 复杂页面不能只按视觉区域拆，要按数据生命周期、状态归属和交互边界拆。顶层 run 状态影响 Chat、Timeline 和 Diff，所以要上移；局部 UI 状态可以留在组件内；派生状态不要重复存。

### 结构化输出 / Prompt / Tool Calling

适合 JD：

- AI 应用前端。
- LLM tool calling。
- structured output。
- eval / prompt 工程协作。

复习卡：

- [15 Structured Output / Tool Calling / Golden Cases](./15-structured-output-tool-calling-golden-cases.md)

口述目标：

> LLM 输出不能只靠自然语言约束，前端需要稳定字段、枚举、错误结构和 schema version。golden cases 用来防 prompt/schema 修改后输出退化。

### Diff / Preview / postMessage

适合 JD：

- 开发者工具。
- 在线编辑器。
- iframe preview。
- 代码变更管理。

复习卡：

- [17 Diff / Preview State Sync](./17-diff-preview-state-sync.md)

口述目标：

> 文件变更要建模成 `FileChange`，而不是字符串。PreviewState 独立于 Run，postMessage 要校验 origin/source/type/payload/previewId。

### 测试 / 性能

适合 JD：

- 前端质量。
- 性能优化。
- 长列表 / 长消息。
- 测试覆盖。

复习卡：

- [18 Testing Stream / Performance Review](./18-testing-stream-and-performance.md)

口述目标：

> AI 前端测试优先测确定性边界：状态机、stream abort、parser、validator、sanitize。性能风险来自长消息、长 diff、Timeline/log 重渲染和自动滚动。

### 后端协作 / 最小全栈

适合 JD：

- AI 应用全栈偏前端。
- SSE 后端协作。
- Node 基础。
- 可观测和排查。

复习卡：

- [19 Minimal SSE Backend / Run Modeling](./19-minimal-sse-backend-and-modeling.md)
- [20 Production Debugging](./20-production-debugging.md)

口述目标：

> 第 9/10 周目标是最小闭环，不是转后端专项。能讲清 `/api/chat`、SSE handler、run id/request id、cancel、timeout、disconnect、health check 和排查路径。

### 工程化 / Vue / Nuxt / 小程序

适合 JD：

- 工程化。
- Vue / Nuxt。
- Monorepo。
- 小程序 / 移动端性能。

复习卡：

- [22 项目故事库：QPilot / guild_web / guild_mp](./22-project-stories-qpilot-guild.md)

口述目标：

> guild_web 证明复杂工程化和多宿主经验；guild_mp 证明小程序包体积、分包、预加载和移动端性能经验；它们和 AI Demo 互补。

## 第三层：追问补充

这些不是开场主动讲，而是面试官追问时拿出来。

| 追问方向 | 对应卡 | 回答抓手 |
|---|---|---|
| SSE vs WebSocket | [11](./11-sse-streaming-chat-abort.md)、[19](./19-minimal-sse-backend-and-modeling.md) | 当前单向推送选 SSE，高频双向协作再选 WebSocket |
| Run 为什么是中心实体 | [09](./09-state-machine-and-stale-response.md)、[21](./21-ai-code-review-workbench-system-design.md) | message/tool/file/finding/preview 都需要任务归属 |
| AbortController 能否替代 runId | [11](./11-sse-streaming-chat-abort.md) | abort 停请求，runId 防旧事件写 UI，两者职责不同 |
| failed vs skipped | [14](./14-tool-timeline-ai-product-ux.md) | failed 是执行失败，skipped 是未执行或被取消 |
| 前端 confirm 是否等于权限 | [16](./16-llm-output-safety-and-confirmation.md) | confirm 是透明和防误触，权限必须后端校验 |
| preview 为什么独立 | [17](./17-diff-preview-state-sync.md)、[21](./21-ai-code-review-workbench-system-design.md) | run done 不代表 preview ready，apply 后 preview 可刷新 |
| golden cases 和单测区别 | [15](./15-structured-output-tool-calling-golden-cases.md) | 单测测确定逻辑，golden cases 防 LLM 输出退化 |
| AI 一直转圈怎么查 | [20](./20-production-debugging.md) | 前端状态 -> Network -> SSE event -> backend run -> tool/model -> proxy |
| Demo 能生产用吗 | [21](./21-ai-code-review-workbench-system-design.md)、[07 Demo 脚本](../demo-design-notes/07-five-minute-demo-script.md) | 不能直接生产；当前证明闭环，生产补 DB/权限/buffer/sandbox/监控 |
| QPilot 你是不是 owner | [22](./22-project-stories-qpilot-guild.md) | 深度参与部分模块，熟悉整体链路，不包装成全平台 owner |

## 第四层：只读材料

这些材料用于补背景，不要求背。

- [03 QPilot Agent 页面拆分](./03-qpilot-agent-page-state-split.md)
- [08 AI Coding 协作开发复盘](./08-ai-coding-review-record.md)
- [10 QPilot 1 分钟故事初稿](./10-qpilot-1min-story.md)
- [13 JD 5 分钟筛选模板](./13-jd-screening-template.md)
- [00 面试卡缺口索引](./00-gap-index.md)

## 30 分钟复习路线

时间不够时按这个走：

```text
0-8 min    21 系统设计
8-15 min   22 项目故事
15-20 min  09 状态机
20-24 min  11 SSE
24-27 min  16 安全
27-30 min  20 排查
```

## 2 小时复习路线

```text
00:00-00:20  21 系统设计 + 07 Demo 脚本
00:20-00:40  22 项目故事
00:40-01:00  09 状态机 + 11 SSE
01:00-01:15  14 Timeline + 16 安全
01:15-01:30  17 Diff/Preview + 18 测试性能
01:30-01:45  19 后端闭环 + 20 排查
01:45-02:00  按 JD 补 React/TS 或 guild_web/guild_mp
```

## 投递前最低通过线

投递前必须能做到：

- 5 分钟 Demo 演示不卡壳。
- QPilot 90 秒讲清楚。
- guild_web / guild_mp 各 60 秒讲清楚。
- 能解释 Run 状态机和 stale response。
- 能解释 SSE parser 和 AbortController。
- 能解释 LLM 输出安全和敏感操作确认。
- 能解释 AI 一直转圈怎么查。
- 能诚实回答 Demo 不是完整生产系统。

## 本周下一步

完成卡包索引后，下一步做：

- JD 筛选模板 v2。
- 英文自我介绍初稿。
- 英文 QPilot 2 分钟稿。
- 综合模拟面试记录。

