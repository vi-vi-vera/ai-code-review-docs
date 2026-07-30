# 第 10 周复盘：部署、监控与排查

## 本周结论

第 10 周不是失败周。

本周把 Demo 从“能跑功能”推进到“能说明怎么跑、怎么验、怎么查”。这周的重点不是搭完整监控平台，而是补齐 AI 产品型前端在交付和排查里的基本能力：页面打不开怎么查、AI 一直转圈怎么查、SSE 断线怎么查，以及如何用 request id / run id 串起前端、后端、模型和工具链路。

这一周的核心收获是：排查不是猜问题，而是分层定位。前端负责人要能从浏览器、静态资源、JS 运行时、API、SSE、后端 run、tool/model、logs/metrics/trace 一层层缩小范围。

## 本周 Demo 增量

- 重写 Demo README：
  - 产品目标与非目标。
  - 本地启动方式。
  - 前端端口 `5173`。
  - 后端端口 `5174`。
  - `/api/chat` SSE curl 验证。
  - `/api/runs/:id/cancel` cancel 验证。
  - `test / build / lint / preview` 命令。
  - 页面打不开排查 checklist。
  - AI 一直转圈排查 checklist。
  - SSE 断线或不实时排查 checklist。
  - debug 字段清单。
  - scope boundaries。
- 新增轻量后端 health endpoint：
  - `GET /api/health`
  - 返回 `status`
  - 返回 `service`
  - 返回 `activeRuns`
  - 返回 `uptimeMs`
  - 返回 `timestamp`
- README 增加 health check curl。
- README 排查链路中增加后端健康检查步骤。

## 本周面试证据

- `A-todos/knowledge-points/10-deployment-monitoring-debugging.md`
- `A-todos/interview-cards/20-production-debugging.md`
- `A-todos/learning-progress.md` 第 10 周记录
- `A-todos/ai-code-review-workbench/README.md`
- `A-todos/ai-code-review-workbench/server/sse-server.mjs`
- `A-todos/ai-code-review-workbench/src/App.tsx`
- `A-todos/ai-code-review-workbench/src/streamAdapter.ts`

## 本周验收

- 第 10 周纯知识文档：通过。
- 前置知识口头验收：通过。
  - AI 一直转圈排查链路：通过。
  - SSE 断线排查链路：通过。
  - Nginx buffering 影响 SSE：通过。
  - logs / metrics / trace 区分：通过。
- Demo README 排查手册：通过。
- 生产排查面试卡：通过。
- 第 10 周 60 秒口述验收：通过。
- health endpoint：通过。
- 验证命令：
  - `npm run test`：5 个测试文件 / 21 条用例通过。
  - `npm run build`：通过。
  - `npm run lint`：通过。

## 口述验收定稿

我会先分层排查，不会只看 loading。第一步看前端状态：当前 run 是 `running`、`tooling`，还是已经 `done/failed`；assistant message 是否还停在 `streaming`。第二步看 Network，确认 `/api/chat` SSE 是否建立，状态码是否正常，响应头是不是 `text/event-stream`，有没有收到 `run_created / message_delta / done / error`。

如果前端连接正常但没有收口，我会用 request id 和 run id 查后端日志，看 run 是否创建、tool 是否卡住、模型是否超时、是否发生 client disconnect。再看代理和环境问题，比如 CORS、HTTPS、Nginx buffering，因为代理 buffering 会导致后端写了事件但浏览器收不到。

最后我会根据状态收口：超时进入 failed 并允许 retry，用户取消进入 cancelled，旧事件按 run id 丢弃。同时用 logs 查单次 run，用 metrics 看错误率、超时率和 P95/P99，用 trace 串起前端、后端、模型和工具链路。

## 是否跑偏

没有。

- 没有扩成完整 DevOps 平台。
- 没有搭完整监控系统。
- 没有做复杂 CI/CD。
- 没有做 Kubernetes。
- 没有伪装成真实生产部署。
- 没有实现 Redis。
- 没有把 README checklist 说成完整线上可观测体系。

本周边界守住了：只做 AI 产品型前端需要掌握的一键跑、健康检查、排查链路和面试表达。

## 仍有缺口

- 还没有真实部署。
- 还没有 Nginx 配置和真实 buffering 验证。
- 还没有日志平台或 trace dashboard。
- health endpoint 只是进程级检查，不代表模型/tool 全链路健康。
- 没有真实鉴权和项目权限检查。
- 没有 event buffer 和断线恢复。
- Redis 只停留在场景口述。
- 还没有完整生产故障演练。

## 本周真正掌握的知识点

- 本地 dev 正常不代表 build / preview / 部署正常。
- 页面打不开要先看服务、端口、静态资源、Console、构建产物。
- AI 一直转圈本质是 run 或 message 没有正确收口。
- SSE 排查要同时看浏览器、后端和代理层。
- `Content-Type: text/event-stream` 是 SSE 排查关键 header。
- Nginx buffering 会让后端已写事件但浏览器收不到。
- request id 串请求链路，run id 串 AI 任务生命周期。
- logs 查单次问题，metrics 看整体健康度，trace 看跨服务链路。
- P95 / P99 比平均值更能暴露 AI 应用长尾体验。
- health endpoint 能确认进程可用，但不能证明业务全链路健康。

## 第 11 周第一件事

进入第 11 周：系统设计与项目故事。

按当前规则，先生成纯知识文档：

`A-todos/knowledge-points/11-system-design-and-project-story.md`

第 11 周第一步要先理解：

- 前端系统设计答题框架。
- AI Code Review Workbench 5 分钟系统设计。
- Chat + Tool Timeline + Diff + Preview 如何串成系统。
- trade-off 怎么讲。
- 项目故事 1 分钟 / 3 分钟结构。
- 如何把 QPilot / guild_web / guild_mp 讲成真实经历，而不是堆功能。

边界提醒：

> 第 11 周目标是把前 10 周 Demo 和知识沉淀转成系统设计与项目表达，不继续无止境加功能。

验收优先级：

- 先补第 11 周纯知识文档。
- 再写 Demo 技术设计文档初版。
- 再沉淀 3 个项目故事。
- 再做 5 道系统设计题提纲。
