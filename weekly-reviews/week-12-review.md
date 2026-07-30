# 第 12 周复盘：投递闭环与模拟面试

## 本周结论

第 12 周完成了 12 周计划的收口。

这一周没有继续加 Demo 功能，而是把前 11 周积累的 Demo、系统设计、项目故事、面试卡和英文材料整理成一套可投递、可演示、可模拟面试的材料包。

当前结论：

> 已达到中文投递最低线。英文开场和 QPilot 项目稿达到可用线，但还需要继续练自然度。下一步不再补泛化文档，而是按具体 JD 做投递记录和压力追问。

## 本周产物

- 第 12 周纯知识文档：
  - `A-todos/knowledge-points/12-application-loop-and-mock-interview.md`
- 5 分钟 Demo 演示脚本：
  - `A-todos/demo-design-notes/07-five-minute-demo-script.md`
- 面试卡包索引：
  - `A-todos/interview-cards/23-interview-card-pack-index.md`
- JD 筛选模板 v2：
  - `A-todos/interview-cards/13-jd-screening-template.md`
- 英文自我介绍：
  - `A-todos/interview-cards/24-english-self-introduction.md`
- 英文 QPilot 项目稿：
  - `A-todos/interview-cards/25-english-qpilot-project-story.md`
- 综合模拟面试记录：
  - `A-todos/weekly-reviews/week-12-mock-interview-record.md`
- 进度表更新：
  - `A-todos/learning-progress.md` 第 12 周记录

## 本周完成的验收

- 第 12 周纯知识文档：完成。
- 5 分钟 Demo 演示脚本：完成。
- 5 分钟 Demo 演示口述：通过，评分 8.5/10。
- 面试卡包索引：完成。
- JD 筛选模板 v2：完成。
- 英文自我介绍 30 秒口述：通过，评分 8.5/10。
- 英文 QPilot 2 分钟口述：通过，评分 8.5/10。
- 综合模拟面试记录：完成。

## 当前可投递材料包

### Demo 主线

- `A-todos/ai-code-review-workbench/README.md`
- `A-todos/demo-design-notes/07-five-minute-demo-script.md`
- `A-todos/demo-design-notes/05-ai-code-review-workbench-system-design.md`
- `A-todos/interview-cards/21-ai-code-review-workbench-system-design.md`

能讲：

- Demo 是什么。
- 为什么不是完整 IDE。
- 用户流程怎么走。
- `Run / Message / ToolCall / FileChange / PreviewState` 怎么建模。
- SSE / parser / stale response 怎么处理。
- LLM 输出安全和敏感操作确认怎么处理。
- AI 一直转圈怎么查。

### 项目故事主线

- `A-todos/interview-cards/22-project-stories-qpilot-guild.md`
- `A-todos/interview-cards/25-english-qpilot-project-story.md`

能讲：

- QPilot 90 秒中文项目故事。
- QPilot 2 分钟英文项目故事。
- guild_web 60 秒工程化项目故事。
- guild_mp 60 秒小程序性能项目故事。
- 如何守住个人职责边界。

### 快速复习主线

- `A-todos/interview-cards/23-interview-card-pack-index.md`

能按四层复习：

- 必背主线。
- 岗位触发。
- 追问补充。
- 只读材料。

### 投递筛选主线

- `A-todos/interview-cards/13-jd-screening-template.md`

能判断：

- 哪些 JD 优先投。
- 哪些 JD 轻量投。
- 哪些 JD 不值得为它改学习路线。
- 投递时主打 Demo、QPilot、guild_web 还是 guild_mp。

## 当前最低可投递线

已经满足：

- 5 分钟 Demo 演示不卡壳。
- Demo 系统设计能讲 5 分钟。
- QPilot 项目故事能讲中英文。
- guild_web / guild_mp 能讲 60 秒。
- 能解释状态机、SSE、stale response、LLM 安全、敏感操作确认。
- 能解释 AI 一直转圈、SSE 断线怎么查。
- 有 JD 筛选模板。
- 有面试卡包索引。

还不完美：

- 项目故事仍缺真实指标、CR、issue 或事故复盘链接。
- 英文表达仍需继续练语速和自然度。
- 5 道系统设计题目前是提纲，还没逐题做压力追问。
- Demo 仍是作品集 Demo，不是生产级系统。
- 真实投递前还需要针对具体 JD 写投递记录。

## 12 周总收获

### 技术能力

- 复杂 React / TypeScript 页面拆分。
- Run-centered 状态建模。
- 状态机与 stale response 防护。
- 流式 Chat、SSE、AbortController。
- Tool Timeline 与 AI 产品 UX。
- Structured output / golden cases。
- LLM 输出安全与确认机制。
- File diff / preview / postMessage。
- 测试与性能复盘。
- 最小 SSE backend。
- 部署、监控与排查。
- 系统设计与项目故事。

### 面试表达能力

- 能讲 Demo。
- 能讲系统设计。
- 能讲真实项目。
- 能讲 trade-off。
- 能讲生产边界。
- 能讲英文开场和英文 QPilot。
- 能按 JD 选择主打材料。

### 认知变化

最重要的一点：

> AI 写代码是趋势，但候选人真正要掌握的是问题定义、状态建模、边界判断、验收能力和面试表达。

这 12 周最大的收益不是“生成了多少代码”，而是把一个 AI 产品前端 Demo 变成了一套可解释、可演示、可追问的能力证明。

## 是否跑偏

没有。

- 没有继续无止境加 Demo 功能。
- 没有把第 12 周变成英语专项。
- 没有把后端扩成专项。
- 没有把 README、监控、权限、Redis 继续扩成生产平台。
- 没有把 QPilot / guild_web / guild_mp 包装成不真实的 owner 经历。
- 没有把作品集 Demo 说成生产系统。

本周边界守住了：投递闭环，而不是继续学习新技术。

## 下一步

从现在开始，不建议继续泛化学习。

下一步应该进入真实投递节奏：

1. 拿一条真实 JD。
2. 用 `13-jd-screening-template.md` 打分。
3. 判断主打 Demo / QPilot / guild_web / guild_mp。
4. 生成一条投递记录。
5. 按 `23-interview-card-pack-index.md` 做 30 分钟复习。
6. 做一轮压力追问。

优先练的压力追问：

- 你这个 Demo 和真实生产系统差在哪里？
- 如果 SSE 中途断线，用户刷新后怎么恢复？
- 如果两个 run 并发，状态怎么隔离？
- 如果 LLM 输出一个危险 patch，前端和后端分别做什么？
- QPilot 里哪些是你亲自做的，哪些只是熟悉？
- guild_web 没有 AI，为什么和这个岗位相关？
- 你现在最大的短板是什么？

## 最终状态

12 周计划完成。

当前不是“所有东西都完美”，而是已经有一套能开始投递的材料：

- 一个 AI 产品前端 Demo。
- 一套系统设计表达。
- 三个真实项目故事。
- 一个面试卡包。
- 一个 JD 筛选模板。
- 一份英文开场。
- 一份英文 QPilot 项目稿。
- 一份综合模拟面试记录。

可以开始投递了。
