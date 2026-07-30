# AI Coding 协作开发复盘

## 任务背景

第 1 周目标是恢复前端手感，并搭出 AI Code Review Workbench 的 Demo 骨架。核心要求是：每周必须有 Demo 增量，每个知识点要沉淀成面试证据，不开第二个作品集主项目。

本轮任务围绕同一个 Demo 推进：

- 初始化 Vite React TS 项目。
- 搭建 Chat / Tool Timeline / Diff Preview 三栏骨架。
- 补 TS 数据模型与 run 顶层状态。
- 补 Chat 最小交互、Toast、Tabs、Modal。
- 完成 10 道 JS/TS/React 手写题。
- 沉淀面试卡与 QPilot 项目回答。

## AI 做了什么

- 生成三栏工作台骨架：`ChatPanel`、`ToolTimeline`、`DiffPreview`。
- 抽离 `mockData.ts`，补 `RunStatusBadge`、`Run`、`RunViewState`、`getRunViewState`。
- 协助 review 和修正 `Toast`、`Tabs`、`Modal` 的边界问题。
- 协助 review 10 道 JS/TS/React 手写题。
- 根据本地证据梳理 QPilot Code Agent 的项目模块和职责边界。
- 沉淀面试卡：复杂页面拆分、run 状态、QPilot 项目故事、hooks/effect、TS 建模。

## 我做了什么

- 创建远程仓库并跑通本地 Vite React TS 项目。
- 确认 Demo 主线只做 AI Code Review / AI Agent 工作台。
- 手写 `Toast`、`Tabs`、`Modal`。
- 手写 10 道 JS/TS/React 题：
  - debounce
  - throttle
  - Result<T>
  - usePrevious
  - 派生状态改写
  - unique
  - flatten
  - sleep
  - PickByValue
  - useMountedRef
- 补充 QPilot 个人实际参与范围：
  - Git 操作面板
  - 部署面板
  - 预览链路
  - Skills 模块
  - build-preview
  - logger 结构化日志与 trace
- 对面试卡口吻提出校正，避免“为了口语而口语”。
- 明确项目表达不能夸大为“整个项目都负责”。

## 人工审查发现的问题

- Toast 关闭时只清空 message，没有关闭 visible 状态；修正为调用 `toastVisible.setFalse`。
- Tabs 中 `items[0].id` 在空数组时会崩；补空数组防护。
- Tabs 被接进主页面后导致三栏工作台重复渲染；临时移除，保留为手写练习组件。
- Modal 一开始把 `useEffect` 放在条件 return 后，违反 Hooks 规则；修正为先调用 hook，再条件返回。
- Modal 点击内容区域会触发关闭；修正为 dialog 内点击只 `stopPropagation`。
- `PickByValue` 一开始写成运行时函数；修正为类型工具。
- `usePrevious` 一开始第一次 render 返回当前值；修正为初始 `undefined`。
- QPilot 项目回答不能把“项目具备能力”说成“我个人负责能力”。

## 验证方式

- 每次关键代码修改后运行：

```bash
npm run build
npm run lint
```

- 人工阅读关键代码：
  - `App.tsx`
  - `types.ts`
  - `mockData.ts`
  - `runViewState.ts`
  - `ChatPanel.tsx`
  - `Tabs.tsx`
  - `Modal.tsx`
  - `useToggle.ts`
- 手写题逐题 review，检查输入、输出、边界和面试讲法。
- QPilot 项目表达先只读检索本地证据，再写入面试卡。

## 复盘结论

AI 适合生成骨架、补文档、做代码 review 和帮助发现边界问题，但不能替代我的判断。尤其是状态归属、Hooks 规则、项目职责真实性、手写题理解，都必须自己掌握。

这次比较有效的协作方式是：

- 让 AI 生成低风险骨架。
- 自己手写基础组件和手写题。
- 让 AI review 边界、类型、lint/build 问题。
- 把每次增量沉淀成面试证据。
- 对项目故事坚持取证，不编造职责和指标。

## 面试回答骨架

如果被问“长期用 AI Coding，怎么避免能力退化”，可以这样答：

> 我会把 AI 当成协作工具，而不是代写工具。比如这次 AI Code Review Workbench Demo，我让 AI 生成骨架、review 代码和辅助沉淀文档，但自己手写了 Toast、Tabs、Modal 和 10 道基础题。AI 改完后，我会用 build/lint 验证，也会检查状态归属、Hooks 规则、类型边界和项目职责表达是否真实。这样 AI 提升效率，但判断、验收和关键能力还在我手里。

## 后续改进

- 每周至少保留 1-2 次不用 AI 的手写练习。
- 复杂功能先写验收标准，再让 AI 动手。
- AI 生成代码后必须检查：
  - 状态边界
  - 类型约束
  - 错误处理
  - Hooks 规则
  - 是否引入过度抽象
  - 是否破坏 Demo 主线
