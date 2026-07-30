# 第 2 周知识点：状态机与异步竞态

## 1. 为什么需要状态机

### 核心概念

状态机用显式状态和事件描述一个对象的生命周期。

基本形式：

```text
current state + event -> next state
```

它适合表达互斥状态，例如：

- idle
- running
- tooling
- done
- failed
- cancelled

### 为什么不用多个 boolean

多个 boolean 容易产生非法组合：

```text
isLoading = true
isDone = true
hasError = true
```

这些状态同时成立时，UI 不知道应该展示 loading、结果还是错误。

显式状态让同一时刻只有一个主状态，非法组合更少，面试中也更容易讲清生命周期。

### 面试说法

当一个任务有明确生命周期，并且状态之间互斥时，我会优先用 `status` 或状态机，而不是多个 boolean。这样可以定义哪些状态允许 cancel，哪些状态允许 retry，哪些状态是终态，并且避免 loading、done、failed 同时出现。

## 2. 状态、事件、转移

### 核心概念

- State：当前处于什么阶段。
- Event：发生了什么动作或结果。
- Transition：当前状态遇到事件后，能不能转到下一个状态。

示例：

```text
idle + submit -> running
running + tool_start -> tooling
running + success -> done
running + fail -> failed
tooling + cancel -> cancelled
failed + retry -> running
done + fail -> invalid
```

### 判断标准

- 用户动作：submit、cancel、retry、confirm。
- 系统结果：success、fail、timeout。
- 外部事件：chunk、tool result、network error。
- 终态：done、failed、cancelled。
- 非法转移：终态被旧事件改回中间态。

### 常见误区

- handler 里到处直接改 status。
- 只定义 happy path，不定义 failed / cancelled。
- 终态还能被旧 callback 改写。
- retry 复用旧任务身份。

## 3. 派生状态

### 核心概念

派生状态是能从原始状态计算出来的 UI 能力或展示状态。

例如：

```text
canCancel = status is running or tooling
canRetry = status is failed or cancelled
isActive = status is running or tooling
```

### 为什么不要重复存

如果同时存 `status` 和 `canRetry`，可能出现：

```text
status = failed
canRetry = false
```

这会导致 UI 和业务状态不一致。

### 面试说法

我会把原始状态作为单一事实来源，按钮能力、展示文案、是否可操作这类值通过函数派生。这样状态规则集中，减少重复 state 造成的不一致。

## 4. 异步竞态是什么

### 核心概念

异步竞态是指多个异步任务完成顺序不确定，后完成的旧任务可能覆盖当前新状态。

常见场景：

- 用户连续提交两次请求。
- 用户 cancel 后旧请求仍然返回。
- 用户 retry 后旧 run 的结果晚到。
- timer / promise / stream chunk 在状态改变后继续执行。

### 典型问题

```text
1. run A started
2. user cancels run A
3. run B started
4. run A response arrives late
5. run A response overwrites run B UI
```

### 面试说法

旧请求覆盖新状态，本质是异步回调缺少身份校验。回调执行时不能只相信闭包里的状态，而要确认它仍属于当前任务，并且当前任务仍处于可写入状态。

## 5. Stale response 防护

### 核心概念

stale response 是已经过期的响应或异步事件。

防护手段：

- 每次请求生成 request id / run id。
- 回调写状态前校验 id 是否仍是当前 id。
- 同时校验当前状态是否仍允许写入。
- cancel / retry 时主动 abort 或清理旧任务。
- 终态不允许旧事件继续改写。

### 最小伪代码

```ts
function shouldApplyEvent(eventRunId: string, currentRun: Run) {
  return (
    eventRunId === currentRun.id &&
    (currentRun.status === 'running' || currentRun.status === 'tooling')
  )
}
```

### 常见误区

- 只判断 id，不判断状态。
- 只处理请求响应，不处理 timer 和 stream chunk。
- 只防 Chat，不防 Timeline / Diff / Preview。
- cancel 后仍允许旧事件 append UI。

## 6. Cancel / Retry / Abort 的关系

### Cancel

用户主动终止当前任务。

需要处理：

- 更新业务状态。
- 停止 loading / streaming。
- 清理或跳过未完成任务。
- 阻止旧异步事件继续写入。

### Retry

重新开始一次新的尝试。

需要处理：

- 生成新的任务身份。
- 重置必要状态。
- 保留或清理旧结果，取决于产品设计。
- 旧任务回调不能污染新任务。

### Abort

中断网络请求或流读取。

注意：

- Abort 是底层能力，不等于完整的业务 cancel。
- Abort 不能保证所有旧 callback 都不会执行。
- 仍然需要 request id / run id 校验。

### 面试说法

Cancel 是业务语义，Abort 是技术手段。用户点击取消后，前端要更新任务状态、收口 UI，并尽量中断网络请求。但即使做了 Abort，也要保留 id 校验，因为旧的 timer、promise 或已经排队的回调仍可能晚到。

## 7. 纯函数状态转移与测试

### 核心概念

状态转移函数最好是纯函数：

```text
input: current state + event
output: next state
```

纯函数好处：

- 不依赖 UI。
- 不触发副作用。
- 易于单测。
- 合法/非法转移规则集中。

### 应该测试什么

- happy path 转移。
- failed / cancelled 分支。
- retry 是否生成新身份。
- 终态是否拒绝旧事件。
- 非法事件是否保持原状态。

### 常见误区

- 只测试合法转移，不测试非法转移。
- 把 toast、请求、timer 都塞进状态机纯函数。
- reducer 或 transition 函数里做副作用。

## 8. 自测题

- 为什么多个 boolean 容易导致非法状态？
- 哪些状态应该被视为终态？
- retry 为什么通常需要新的 request id / run id？
- AbortController 为什么不能替代 stale response 防护？
- 状态转移函数为什么适合写单测？
- 如果 `done` 后又收到 fail 事件，应该怎么处理？
