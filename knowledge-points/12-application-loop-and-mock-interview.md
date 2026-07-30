# 第 12 周知识点：投递闭环与模拟面试

## 1. 本周目标

第 12 周解决的问题是：把前 11 周的 Demo、知识点、面试卡和项目故事整理成可以开始投递、演示和模拟面试的一套材料。

本周不做：

- 不继续加 Demo 功能。
- 不重写整个 README。
- 不继续扩后端、权限、Redis、监控平台。
- 不把英文表达做成完整英语面试专项。
- 不无限整理文档而不开始模拟面试。

本周要掌握：

- 5 分钟 Demo 演示脚本怎么组织。
- 面试卡包怎么压缩和排序。
- JD 怎么判断匹配度。
- 英文自我介绍和 QPilot 项目稿怎么压到可用。
- 模拟面试怎么从单题背诵切到综合问答。
- 面试时如何诚实表达边界，不把 Demo 或真实项目夸大。

边界提醒：

> 第 12 周不是继续学习新技术，而是把已有能力包装成“可投递、可演示、可问答”的最终闭环。

## 2. 投递闭环是什么

投递闭环不是只投简历。

完整闭环包括：

```text
岗位筛选
  -> 简历 / 作品集匹配
  -> Demo 能打开或能本地跑
  -> 5 分钟演示能讲清楚
  -> 项目故事能回答追问
  -> 技术卡能覆盖高频问题
  -> 模拟面试暴露漏洞
  -> 根据反馈修材料
```

面试说法：

> 我会把投递当成一个闭环，而不是只准备简历。先筛 JD，看岗位是否需要 AI 产品前端、React、复杂状态、流式体验和工程化能力；再用 Demo、项目故事和面试卡证明这些能力；最后通过模拟面试找出表达不清或证据不足的地方。

## 3. 5 分钟 Demo 演示结构

5 分钟不是逐个点 UI。

推荐结构：

```text
0:00-0:30  一句话定位
0:30-1:20  用户核心流程
1:20-2:20  三个关键能力
2:20-3:20  状态 / 协议 / 安全
3:20-4:20  测试 / 排查 / 生产边界
4:20-5:00  总结和可追问点
```

### 0:00-0:30 一句话定位

回答：

> 这是一个 AI Code Review Workbench，目标是展示 AI Agent 类前端的核心闭环：流式 Chat、Tool Timeline、结构化 findings、File Diff、Preview，以及 cancel、retry、apply/reject 和排查链路。

### 0:30-1:20 用户核心流程

讲路径：

```text
输入 review 请求
  -> 创建 run
  -> SSE 流式返回 assistant message 和 tool status
  -> 查看 structured findings 和 file diff
  -> 预览结果
  -> apply/reject/cancel/retry
```

不要陷入：

- 每个按钮都解释。
- 每个 mock 数据都解释。
- 只讲 UI，不讲状态和边界。

### 1:20-2:20 三个关键能力

优先讲：

- 流式输出：message_delta 追加到同一条 assistant message。
- 工具过程透明：Tool Timeline 让用户知道 AI 做到哪一步。
- 文件变更闭环：FileChange 可以 diff、preview、apply/reject。

### 2:20-3:20 状态 / 协议 / 安全

必须点名：

- `Run` 是中心实体。
- `runId` 防 stale response。
- SSE parser 处理半包和多 frame。
- LLM 输出要 sanitize。
- 敏感操作要 confirm，后端做权限校验。
- preview/postMessage 要校验 origin/source/type/payload/previewId。

### 3:20-4:20 测试 / 排查 / 生产边界

讲：

- 状态机、stream abort、parser、validator、sanitize 都有单测思路。
- README 有一键跑、health check、SSE curl、页面打不开、AI 转圈、SSE 断线排查。
- 当前是最小 Node backend + 内存 Map。
- 生产要补数据库、权限、event buffer、真实 sandbox、监控。

### 4:20-5:00 总结

收束：

> 这个 Demo 不是完整 IDE，而是用最小闭环证明我对 AI 产品型前端的理解：流式体验、工具过程可见、状态一致性、安全确认、性能风险和线上排查。

## 4. 面试卡包怎么整理

面试卡太多时，不能全部背。

第 12 周要把卡分成 4 层。

### 第一层：必背主线

必须能随时讲：

- AI Code Review Workbench 系统设计。
- Run 状态机与 stale response。
- SSE / stream / AbortController。
- Tool Timeline 与用户掌控感。
- LLM 输出安全与确认机制。
- 生产排查。
- QPilot 项目故事。

### 第二层：按岗位触发

看 JD 决定是否重点复习：

- React / TS：组件拆分、状态归属、hooks、TS modeling。
- 工程化：guild_web、Monorepo、Nuxt、分包、CI。
- 小程序 / 移动端：guild_mp、主包 2M、preloadRule、Feed 预数据。
- 性能：长消息、长 diff、虚拟列表、Profiler。
- 后端协作：最小 SSE backend、requestId/runId、health endpoint。

### 第三层：追问补充

用于面试官深挖：

- SSE vs WebSocket。
- 内存 Map vs 数据库。
- mock preview vs real sandbox。
- 前端 confirm vs 后端权限。
- golden cases vs 单元测试。
- logs vs metrics vs trace。

### 第四层：只读不背

不需要硬背：

- 每个 UI 细节。
- 每个 mock case 的完整内容。
- 每条测试用例名称。
- 具体代码行。

面试说法：

> 我准备面试卡时会按主线、岗位触发、追问补充、只读材料分层。这样不会把所有文档都平均用力，而是先保证系统设计、状态机、SSE、安全、排查和项目故事这些高频能力稳定。

## 5. JD 筛选怎么判断

JD 筛选不是看关键词越多越好，而是判断你能否用现有材料证明匹配。

### 高匹配信号

适合优先投：

- AI 应用前端。
- AI Agent / Copilot / Code Review / Chatbot。
- React + TypeScript。
- 流式输出 / SSE / WebSocket。
- 复杂状态管理。
- 前端工程化。
- 性能优化。
- 安全和权限意识。
- 线上排查、监控、可观测。

### 中等匹配信号

可以投，但要调整话术：

- 普通中后台 React。
- 平台型前端。
- 工程效率平台。
- 低代码 / 开发者工具。
- Vue / Nuxt 工程化。
- 小程序性能。

### 低匹配信号

谨慎投：

- 纯视觉动效岗。
- 纯后端岗。
- 纯算法 / 模型训练岗。
- 强 Node 基建但前端比例很低。
- 强 3D / 游戏引擎方向。
- 要求多年真实线上 AI Agent owner，且不能接受 Demo 作品集。

### 筛选表最小字段

每个 JD 记录：

- 公司 / 岗位。
- 核心关键词。
- 匹配点。
- 缺口。
- 主打故事。
- 是否投递。
- 需要补的材料。

## 6. 英文表达边界

第 12 周英文只保两个内容：

- 1 分钟自我介绍。
- 2 分钟 QPilot 项目稿。

不要做：

- 完整英文系统设计。
- 所有面试卡英文版。
- 复杂语法润色。

英文目标是：

- 能自然开场。
- 能解释做过什么。
- 能讲清 QPilot 和 Demo 的关系。
- 被追问时能切回中文或用简单英文说明边界。

英文 QPilot 最小结构：

```text
Project: what QPilot is.
Challenge: why Agent UI is complex.
My role: what I worked on.
Solution: how the experience was structured.
Outcome: what I learned and how it connects to my demo.
```

## 7. 模拟面试怎么做

模拟面试不是继续背答案，而是制造不确定性。

推荐顺序：

### 第一轮：作品集演示

问题：

- 请用 5 分钟介绍你的 Demo。
- 你为什么做这个项目？
- 这个项目和真实项目有什么关系？

目标：

- 能讲完。
- 不超时太多。
- 不陷入 UI 细节。

### 第二轮：系统设计

问题：

- 设计一个 AI Agent 工作台。
- 设计 Chat + Tool + Diff + Preview。
- 设计长对话流式消息性能优化。

目标：

- 能从目标和非目标开始。
- 能讲数据模型和状态机。
- 能讲协议、安全、性能、排查。

### 第三轮：项目深挖

问题：

- QPilot 你具体负责什么？
- guild_web 的工程复杂度是什么？
- guild_mp 怎么守住主包 2M？

目标：

- 不夸大边界。
- 能说清职责。
- 能说出难点和方案。

### 第四轮：故障排查

问题：

- AI 一直转圈怎么查？
- SSE 断线怎么查？
- apply 文件失败怎么收口？

目标：

- 能按层排查。
- 能说 requestId/runId。
- 能说 failed/cancelled/retry 收口。

## 8. 面试时最重要的边界

### Demo 边界

可以说：

- 这是作品集 Demo。
- 当前用 mock + 最小 Node backend 打通闭环。
- 生产要补数据库、权限、event buffer、真实 sandbox、监控。

不要说：

- 不要说这是完整 IDE。
- 不要说已经具备完整生产权限系统。
- 不要说 mock preview 是真实 sandbox。

### 项目边界

可以说：

- 我深度参与某些模块。
- 我熟悉整体链路。
- 我能讲协作边界。

不要说：

- 不要把整个平台包装成个人 owner。
- 不要编造指标。
- 不要把团队能力全部说成个人产出。

### 技术边界

可以说：

- 当前方案适合 Demo 或当前阶段。
- 生产会演进。
- 这个 trade-off 是为了控制复杂度。

不要说：

- 不要把最小实现说成最终架构。
- 不要为了显得高级而引入不需要的 Redis / MQ / WebSocket。

## 9. 第 12 周验收清单

本周完成后，至少要有：

- 5 分钟 Demo 演示脚本。
- 面试卡包索引。
- JD 筛选模板 v2。
- 英文自我介绍初稿。
- 英文 QPilot 2 分钟稿。
- 一轮综合模拟面试记录。
- 第 12 周复盘。

最低可投递版本：

- 中文 5 分钟 Demo 能讲。
- QPilot / guild_web / guild_mp 能讲。
- 系统设计主线能讲。
- 生产排查能讲。
- README 能让面试官本地跑或看懂怎么跑。

## 10. 自测题

1. 5 分钟 Demo 演示前 30 秒怎么开场？
2. 为什么 Demo 演示不能逐个解释 UI？
3. 面试卡包第一层必背有哪些？
4. JD 里哪些关键词说明高度匹配？
5. 如果 JD 偏后端，你怎么判断是否投？
6. 英文表达为什么只保自我介绍和 QPilot？
7. 模拟面试和背题有什么区别？
8. 面试官问“这个 Demo 能生产用吗”怎么回答？
9. 面试官问“QPilot 你是不是 owner”怎么回答？
10. 第 12 周最小可投递版本是什么？
