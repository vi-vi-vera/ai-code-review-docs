# 第 2 周复盘：状态机与竞态

## 本周结论

第 2 周不是失败周。

本周有明确 Demo 增量：AI Code Review Workbench 已支持 run 状态机、cancel / retry、failed mock、tooling mock、stale response 防护，并补了 `transitionRun` 最小单测。

## 本周 Demo 增量

- `run.status` 从静态 mock 变成 `activeRun` 状态。
- Chat 提交后进入 `running`。
- Tool Timeline 跟随 run 推进：`pending -> running -> success`。
- 支持 `Cancel`，进入 `cancelled`。
- 支持 `Fail mock`，进入 `failed`。
- 支持 `Retry`，生成新 run id。
- 用 `activeRunRef` + `isRunCurrent(runId)` 防止旧 assistant / tool callback 污染当前 run。
- 抽出 `transitionRun(run, event)`。
- 补 `runStateMachine.test.ts`，覆盖合法和非法状态转移。

## 本周面试证据

- `A-todos/interview-cards/09-state-machine-and-stale-response.md`
- `A-todos/demo-design-notes/01-run-state-machine.md`
- `A-todos/ai-code-review-workbench/src/runStateMachine.ts`
- `A-todos/ai-code-review-workbench/src/runStateMachine.test.ts`
- `A-todos/interview-cards/10-qpilot-1min-story.md`

## 是否跑偏

没有跑偏。

本周所有学习都挂到了同一个 Demo，没有开第二个作品集主项目，也没有扩成真实后端或完整 SSE 服务。Vitest 单测属于状态机证据，不是额外工程化发散。

## 仍有缺口

- 累计 20 道 JS / TS / React 手写题是否完成：待确认。
- QPilot 1 分钟故事还缺真实指标、CR / issue、事故或 bug 复盘证据：待用户补充。

## 第 3 周第一件事

进入第 3 周：SSE 与流式 Chat。

第一步不要接真实后端，先在 Demo 中用 mock chunks 实现 assistant 流式输出，并支持 `Stop generating`。验收优先级是：

- 流式文本可演示。
- stop 能中断后续 chunks。
- 中断后旧 callback 不继续写入。
- 沉淀 SSE / AbortController 面试卡。
