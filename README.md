# AI 产品前端 12 周学习与面试材料

这个仓库用于保存 **AI 产品型前端 12 周准备计划** 的学习文档、面试卡、Demo 设计笔记、周复盘和投递前材料。

可运行 Demo 在单独的 Git 仓库里：

```text
A-todos/ai-code-review-workbench
```

它有自己的 Git 历史和远程仓库，因此本仓库不会追踪 `ai-code-review-workbench/` 目录。

## 仓库内容

```text
A-todos/
  ai-product-frontend-12-week-plan.md   # 12 周学习计划
  career-capability-gap-plan.md         # 能力差距分析
  learning-progress.md                  # 每周进度表
  knowledge-points/                     # 纯知识点文档
  interview-cards/                      # 面试卡与口述稿
  demo-design-notes/                    # Demo 设计笔记与演示脚本
  weekly-reviews/                       # 每周复盘记录
```

## 推荐阅读顺序

第一次打开仓库，建议按这个顺序看：

1. `learning-progress.md`
2. `knowledge-points/00-index.md`
3. `demo-design-notes/07-five-minute-demo-script.md`
4. `interview-cards/23-interview-card-pack-index.md`
5. `weekly-reviews/week-12-review.md`

## 最终材料入口

### Demo 演示

- `demo-design-notes/07-five-minute-demo-script.md`
- `demo-design-notes/05-ai-code-review-workbench-system-design.md`
- `interview-cards/21-ai-code-review-workbench-system-design.md`

### 面试卡包

- `interview-cards/23-interview-card-pack-index.md`
- `interview-cards/13-jd-screening-template.md`
- `interview-cards/22-project-stories-qpilot-guild.md`
- `interview-cards/24-english-self-introduction.md`
- `interview-cards/25-english-qpilot-project-story.md`

### 最终复盘

- `weekly-reviews/week-11-review.md`
- `weekly-reviews/week-12-mock-interview-record.md`
- `weekly-reviews/week-12-review.md`

## 面试前怎么用

### 30 分钟快速复习

先打开：

```text
interview-cards/23-interview-card-pack-index.md
```

推荐顺序：

1. 系统设计卡。
2. 项目故事。
3. 状态机与 stale response。
4. SSE 与流式输出。
5. LLM 输出安全。
6. 生产排查。

### JD 筛选

使用：

```text
interview-cards/13-jd-screening-template.md
```

目标是判断：

- 是否值得投递。
- 面试主打 Demo、QPilot、guild_web 还是 guild_mp。
- 需要复习哪些面试卡。
- 这条 JD 是否值得额外补材料。

### Demo 演示

使用：

```text
demo-design-notes/07-five-minute-demo-script.md
```

里面包含：

- 5 分钟时间轴。
- 屏幕操作提示。
- 讲解词。
- 3 分钟压缩版。
- 90 秒电梯版。
- 常见追问入口。

## 可运行 Demo

真实可运行 Demo 在：

```text
A-todos/ai-code-review-workbench
```

进入该目录后运行：

```bash
npm install
npm run dev -- --host 0.0.0.0 --port 5173
npm run dev:server
```

完整启动方式、SSE 验证、Cancel 验证和排查手册见：

```text
A-todos/ai-code-review-workbench/README.md
```

## 当前状态

12 周计划已经完成。

当前状态：

- 中文面试：达到最低可投递线。
- 英文自我介绍和英文 QPilot：可用，但还需要练自然度。
- 下一步：拿真实 JD，用 JD 筛选模板生成投递记录，并做压力追问。

## 推送到远程 Git 仓库

当前目录已经初始化为 Git 仓库。

当前分支：

```bash
main
```

创建 GitHub / GitLab 空仓库后，在 `A-todos/` 目录下执行：

```bash
git remote add origin <remote-repo-url>
git push -u origin main
```

查看当前状态：

```bash
git status --short --branch
```

说明：

`ai-code-review-workbench/` 是单独的 Demo Git 仓库，已在本仓库 `.gitignore` 中忽略。
