# 第 9 周知识点：最小 SSE 后端与后端建模

## 1. 本周目标

第 9 周解决的问题是：AI 应用全栈偏前端如何打通一个最小后端闭环，让前端不再只依赖 mock stream。

本周不做：

- 不做完整后端项目。
- 不做完整 CRUD。
- 不做数据库迁移。
- 不做完整权限平台。
- 不做队列平台。
- 不做 Redis 实作。
- 不做复杂部署排查。

本周要掌握：

- AI 应用最小后端实体模型。
- 最小 SSE handler。
- run id / request id 的作用。
- 后端 run 状态机。
- cancel / timeout / error 事件。
- 错误码设计。
- 日志字段清单。
- Redis 使用场景口述。

边界提醒：

> 这里要撑住的是 AI 应用全栈偏前端追问，不是转后端。保留实体模型、SSE、run 状态机、错误码、日志字段、Redis 使用场景口述即可。

## 2. 最小后端闭环是什么

一个最小 AI Chat / Code Review 后端闭环通常包含：

1. 前端提交请求。
2. 后端创建 run。
3. 后端通过 SSE 推送 message / tool / finding 事件。
4. 前端按 run id 消费事件。
5. 用户可以 cancel。
6. 后端推送 done / failed / cancelled。
7. 日志里能用 request id / run id 排查。

第 9 周只需要做到：

- 能创建或等价创建 run。
- 能推 SSE。
- 能 mock tool calling。
- 能 cancel。
- 有错误事件。
- 有结构化日志字段。
- 有实体模型和错误码说明。

## 3. 核心实体模型

### User

表示用户身份。

最小字段：

- `id`
- `name`

关注点：

- 真实系统里权限最终由后端校验。
- 第 9 周不用做完整登录系统。

### Project

表示代码项目或工作区。

最小字段：

- `id`
- `ownerId`
- `name`

关注点：

- run 必须属于某个 project。
- tool 读写文件前，后端应校验用户是否有 project 权限。

### Run

表示一次 AI 任务。

最小字段：

- `id`
- `projectId`
- `userId`
- `status`
- `createdAt`
- `updatedAt`
- `requestId`

状态：

- `created`
- `running`
- `tooling`
- `failed`
- `cancelled`
- `done`

### Message

表示用户、assistant、tool 的消息。

最小字段：

- `id`
- `runId`
- `role`
- `content`
- `status`
- `createdAt`

### ToolCall

表示一次工具调用。

最小字段：

- `id`
- `runId`
- `name`
- `status`
- `input`
- `output`
- `errorCode`
- `startedAt`
- `endedAt`

### FileChange

表示 AI 生成的文件变更建议。

最小字段：

- `id`
- `runId`
- `path`
- `type`
- `oldContent`
- `newContent`
- `status`

状态：

- `suggested`
- `applied`
- `rejected`

## 4. 实体关系

```text
User 1 ── n Project
User 1 ── n Run
Project 1 ── n Run
Run 1 ── n Message
Run 1 ── n ToolCall
Run 1 ── n FileChange
```

面试说法：

> 我会以 Run 作为一次 AI 任务的中心实体。Message、ToolCall、FileChange 都挂在 Run 下，前端消费事件时也围绕 run id 做状态同步和 stale event 防护。

## 5. 最小 SSE 接口

可以有两种最小设计。

### 方案 A：分离 run 创建和事件流

```text
POST /api/runs
GET /api/runs/:id/events
POST /api/runs/:id/cancel
```

优点：

- run 生命周期清楚。
- cancel 接口自然。
- 适合后续扩展。

缺点：

- 前端要先创建 run，再连接 events。

### 方案 B：一个 /api/chat 直接推流

```text
POST /api/chat
```

优点：

- 最简单。
- 适合 Demo。

缺点：

- cancel 和 run 查询要额外设计。
- 长期演进不如 run/event 分离清晰。

第 9 周可以选简单方案，但面试要能讲清两种取舍。

## 6. SSE handler 做什么

最小 SSE handler 需要：

- 设置响应头。
- 生成或读取 run id。
- 写入 stream event。
- 定期 flush。
- 处理 client disconnect。
- 处理 timeout。
- 处理 cancel。
- 推送 error / done。

SSE 响应头：

```http
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive
```

事件格式：

```text
event: message_delta
data: {"runId":"run-1","content":"Found"}

event: tool_status
data: {"runId":"run-1","toolCallId":"tool-1","status":"running"}

event: done
data: {"runId":"run-1"}
```

## 7. run id 和 request id

### run id

run id 表示业务任务。

用于：

- 前端判断事件是否属于当前 run。
- 后端查询 run 状态。
- cancel 指定 run。
- message/tool/file_change 归属。

### request id

request id 表示一次 HTTP 请求或链路追踪。

用于：

- 日志串联。
- 排查某次请求。
- 关联网关、后端、LLM 调用日志。

一句话：

> run id 管业务生命周期，request id 管排查链路。

## 8. 后端 run 状态机

最小状态：

```text
created -> running -> tooling -> done
created -> running -> failed
running -> cancelled
tooling -> cancelled
tooling -> failed
failed -> running(retry, new run)
cancelled -> running(retry, new run)
```

关键规则：

- `done / failed / cancelled` 是终态。
- cancel 后不应继续推 done。
- timeout 后进入 failed 或 timeout error。
- retry 建议创建新 run id。
- tool failed 不一定整个 run failed，取决于是否可恢复。

## 9. 错误码设计

第 9 周准备 4-6 个即可：

| 错误码 | 含义 | 前端处理 |
|---|---|---|
| `RUN_NOT_FOUND` | run 不存在 | 提示刷新或重新开始 |
| `RUN_CANCELLED` | run 已取消 | 停止接收事件，展示 cancelled |
| `TOOL_FAILED` | 工具调用失败 | 展示失败工具和 retry |
| `UNAUTHORIZED_PROJECT` | 无项目权限 | 提示无权限，不重试 |
| `STREAM_TIMEOUT` | 流超时 | run 进入 failed，可 retry |
| `INVALID_EVENT` | 事件结构不合法 | 降级或 failed，记录 raw |

错误事件可以是：

```json
{
  "type": "error",
  "runId": "run-1",
  "error": {
    "code": "STREAM_TIMEOUT",
    "message": "Stream timed out",
    "retryable": true
  }
}
```

## 10. 日志字段清单

最小结构化日志字段：

- `requestId`
- `runId`
- `userId`
- `projectId`
- `messageId`
- `toolCallId`
- `eventType`
- `runStatus`
- `errorCode`
- `durationMs`
- `timestamp`

面试说法：

> 我不会只打自然语言日志。AI 应用排查时最重要的是能沿着 request id / run id 串起前端请求、SSE 事件、tool call、错误码和耗时。

## 11. cancel / timeout / disconnect

### cancel

用户主动取消。

后端要做：

- 标记 run 为 `cancelled`。
- 停止继续推送。
- 取消可取消的下游调用。
- 推送 cancelled 事件或让前端主动收口。

### timeout

系统超时。

后端要做：

- 标记 run 为 `failed`。
- error code 用 `STREAM_TIMEOUT`。
- retryable 通常为 true。
- 日志记录 duration。

### disconnect

浏览器断开连接。

后端要做：

- 停止写 response。
- 清理 timer。
- 记录 disconnect。
- 是否取消 run 取决于产品设计。

## 12. Redis 使用场景口述

第 9 周不要求实现 Redis，但要能说场景：

- event buffer：SSE 断线后短时间恢复事件。
- rate limit：限制用户请求频率。
- distributed lock：避免同一个 run 被多个 worker 同时处理。
- session cache：缓存用户 session 或 project 权限。
- cancel flag：多实例下让 worker 感知 run 被取消。

边界：

> Redis 是可靠性和多实例协作工具，不是第 9 周必须实现的功能。当前只做口述和设计边界。

## 13. 最小实现建议

第 9 周 Demo 可以这样做：

- 在同一个仓库增加一个最小 Node / Express server。
- 用内存 Map 存 runs。
- `/api/chat` 或 `/api/runs/:id/events` 推 mock SSE。
- 每个 event 带 `runId`。
- mock tool calling：
  - `tool_status running`
  - `message_delta`
  - `tool_status success`
  - `done`
- cancel 只做内存状态标记。
- 日志打印 requestId / runId / eventType。

不做：

- 数据库。
- 登录。
- 权限平台。
- 队列。
- Redis。
- 完整 CRUD。

## 14. 面试回答模板

如果被问“AI 应用全栈偏前端如何打通最小闭环”，可以这样答：

我会以 run 为中心建模。前端提交任务后，后端创建 run，并通过 SSE 按事件推送 message、tool status、file change、done 或 error。所有事件都带 run id，前端收到后先校验是否属于当前 active run，避免旧事件污染 UI。

后端最小实体包括 user、project、run、message、tool_call、file_change。第 9 周不做完整 CRUD 或数据库迁移，可以先用内存存储跑通闭环，但设计上要知道这些实体关系。

可靠性上，我会准备错误码和日志字段。错误码比如 `RUN_NOT_FOUND`、`RUN_CANCELLED`、`TOOL_FAILED`、`UNAUTHORIZED_PROJECT`、`STREAM_TIMEOUT`；日志至少带 request id、run id、user id、project id、tool call id、error code 和 duration。Redis 只做口述场景，比如 event buffer、rate limit、分布式锁、session cache，不在这一周实现。

## 15. 自测题

1. run id 和 request id 有什么区别？
2. 最小 SSE handler 要做哪些事？
3. 为什么 run 是 AI 应用后端中心实体？
4. message、tool_call、file_change 为什么都挂在 run 下？
5. cancel、timeout、disconnect 有什么区别？
6. 第 9 周为什么不做完整 CRUD？
7. 错误码至少应该准备哪些？
8. 日志字段至少应该有哪些？
9. Redis 在 AI 应用里有哪些使用场景？
