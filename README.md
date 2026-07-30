# AI Product Frontend 12-Week Learning Portfolio

This repository stores the learning notes, interview cards, weekly reviews, and delivery materials for a 12-week AI product frontend preparation plan.

The runnable demo lives in a separate Git repository:

```text
A-todos/ai-code-review-workbench
```

That demo repository is intentionally not tracked here, because it has its own Git history and can be pushed independently.

## What This Repository Contains

```text
A-todos/
  ai-product-frontend-12-week-plan.md   # 12-week plan
  career-capability-gap-plan.md         # capability gap analysis
  learning-progress.md                  # week-by-week progress table
  knowledge-points/                     # pure knowledge docs
  interview-cards/                      # interview answer cards
  demo-design-notes/                    # demo design docs and scripts
  weekly-reviews/                       # weekly review records
```

## Recommended Reading Order

Start here:

1. `learning-progress.md`
2. `knowledge-points/00-index.md`
3. `demo-design-notes/07-five-minute-demo-script.md`
4. `interview-cards/23-interview-card-pack-index.md`
5. `weekly-reviews/week-12-review.md`

## Key Final Materials

### Demo Presentation

- `demo-design-notes/07-five-minute-demo-script.md`
- `demo-design-notes/05-ai-code-review-workbench-system-design.md`
- `interview-cards/21-ai-code-review-workbench-system-design.md`

### Interview Card Pack

- `interview-cards/23-interview-card-pack-index.md`
- `interview-cards/13-jd-screening-template.md`
- `interview-cards/22-project-stories-qpilot-guild.md`
- `interview-cards/24-english-self-introduction.md`
- `interview-cards/25-english-qpilot-project-story.md`

### Final Reviews

- `weekly-reviews/week-11-review.md`
- `weekly-reviews/week-12-mock-interview-record.md`
- `weekly-reviews/week-12-review.md`

## How To Use Before an Interview

### 30-Minute Review

Use:

```text
interview-cards/23-interview-card-pack-index.md
```

Recommended order:

1. System design card.
2. Project stories.
3. State machine and stale response.
4. SSE and streaming.
5. LLM output safety.
6. Production debugging.

### JD Screening

Use:

```text
interview-cards/13-jd-screening-template.md
```

The goal is to decide:

- whether to apply,
- which story to lead with,
- which interview cards to review,
- and whether the JD is worth extra preparation.

### Demo Script

Use:

```text
demo-design-notes/07-five-minute-demo-script.md
```

The script includes:

- 5-minute timeline,
- screen actions,
- speaking notes,
- 3-minute compressed version,
- 90-second elevator version,
- common follow-up questions.

## Runnable Demo

The actual demo is a separate repository:

```text
A-todos/ai-code-review-workbench
```

Inside that directory:

```bash
npm install
npm run dev -- --host 0.0.0.0 --port 5173
npm run dev:server
```

See:

```text
A-todos/ai-code-review-workbench/README.md
```

for full setup, SSE verification, cancel verification, and troubleshooting.

## Current Status

The 12-week plan is complete.

Current state:

- Chinese interview readiness: minimum viable.
- English intro and QPilot story: usable, still needs fluency practice.
- Next action: use a real JD, fill in the JD screening template, and run pressure follow-up practice.

## Push To A Remote Git Repository

This directory is already initialized as a Git repository.

Current branch:

```bash
main
```

After creating an empty remote repository on GitHub or GitLab, run:

```bash
git remote add origin <remote-repo-url>
git push -u origin main
```

Check the current status:

```bash
git status --short --branch
```

The runnable demo under `ai-code-review-workbench/` is a separate Git repository, so it is intentionally ignored by this repository.
