# Run 状态机草稿

## 目标

用一个明确的 `run.status` 串起 Chat、Tool Timeline、Diff Preview 和后续 cancel/retry。避免页面里散落多个 boolean，例如 `isLoading`、`isDone`、`hasError`，导致状态组合不一致。

## 状态

| 状态 | 含义 | UI 映射 |
|---|---|---|
| `idle` | 还没有任务，或等待用户输入 | Chat 可输入；Timeline / Diff 为空态 |
| `running` | assistant 正在生成文本或 review chunks | Chat 显示 streaming；主按钮可 Stop |
| `tooling` | Agent 正在执行工具 | Timeline 高亮 running tool；Chat 显示工具执行中 |
| `failed` | 当前 run 失败 | 展示错误说明；可 Retry |
| `cancelled` | 用户取消当前 run | 展示已取消；可 Retry |
| `done` | 当前 run 完成 | Diff 可 review；后续可 confirm / reject |

## 主路径

```text
idle -> running -> tooling -> running -> done
```

说明：

- `running` 表示模型生成或解释阶段。
- `tooling` 表示工具调用阶段，如 parse diff、inspect state flow、draft review comments。
- 工具结束后可以回到 `running`，继续生成解释或总结。

## 失败路径

```text
running -> failed
tooling -> failed
```

失败来源：

- 模型生成失败。
- 工具调用失败。
- 结构化数据解析失败。
- 网络中断或超时。

UI 处理：

- 保留 `runId`。
- 展示可理解错误。
- 允许用户 retry。
- 不清空已有消息和 timeline，方便排查。

## 取消路径

```text
running -> cancelled
tooling -> cancelled
```

取消规则：

- 只有活跃状态允许 cancel。
- `idle`、`failed`、`cancelled`、`done` 不需要 cancel。
- cancel 后不再接收旧 run 的 chunks。

## 重试路径

```text
failed -> running
cancelled -> running
```

重试规则：

- retry 应创建新的 run，或至少生成新的 active run id。
- 旧 run 返回的 chunk 必须被丢弃，避免 stale response 覆盖新状态。
- 原 run 的错误信息可以保留在历史记录中。

## UI 操作能力

| 派生能力 | 规则 |
|---|---|
| `isActive` | `status === 'running' || status === 'tooling'` |
| `canCancel` | `status === 'running' || status === 'tooling'` |
| `canRetry` | `status === 'failed' || status === 'cancelled'` |
| `canReviewResult` | `status === 'done'` |

这些能力应从 `run.status` 派生，不重复存储。

## 为什么不用多个 boolean

不推荐：

```ts
{
  isLoading: true,
  isTooling: true,
  isDone: true,
  hasError: false
}
```

问题：

- 容易出现互相矛盾的组合。
- 每个组件可能维护自己的状态解释。
- cancel/retry 时很难统一恢复。

推荐：

```ts
type RunStatus = 'idle' | 'running' | 'tooling' | 'failed' | 'cancelled' | 'done'
```

再通过 `getRunViewState(run)` 推导 UI 能力。

## 和当前 Demo 的关系

当前已实现：

- `RunStatus`
- `Run`
- `RunViewState`
- `getRunViewState(run)`
- `RunStatusBadge`
- Chat submit 后追加 user message 和 mock assistant message

下一步要实现：

- `run.status` 从 mock 常量变成可变化状态。
- Start review：`idle/done/failed/cancelled -> running`。
- Mock tool start：`running -> tooling`。
- Mock tool finish：`tooling -> running`。
- Done：`running -> done`。
- Cancel：`running/tooling -> cancelled`。
- Retry：`failed/cancelled -> running`。

## 面试回答骨架

> 我会用一个显式 run 状态机管理 Agent 任务，而不是用多个 boolean 拼状态。因为一次 Agent run 会同时影响 Chat、Timeline、Diff 和 Preview，顶层 `run.status` 能保证这些区域对同一个任务有一致理解。比如 `running` 时 Chat streaming，`tooling` 时 Timeline 高亮工具，`failed/cancelled` 时允许 retry，`done` 时 Diff 可以 review。`canCancel`、`canRetry` 这类 UI 能力从 `run.status` 派生，避免重复状态不一致。
