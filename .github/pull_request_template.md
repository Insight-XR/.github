## What and why

<!-- What changed, what a user now sees or does differently, and the problem it fixes. -->

## Type

<!-- Tick every type that applies, then delete the sections below that don't. -->

- [ ] Backend
- [ ] Frontend
- [ ] Database migration
- [ ] Infra / CI

### Backend

- [ ] AI gates run on the latest commit and the result posted on this PR (Sidecar-RFQ: ask Claude Code or Codex to "run the ai gates"; the [`ai-gates` skill](https://github.com/Insight-XR/mindmap/blob/main/.claude/skills/ai-gates/SKILL.md) has the steps)
- [ ] Agent, prompt or planner change: replay or eval proof linked here

### Frontend

<!-- Made-up data only; no customer data in screenshots. A short video or GIF when a pair can't show it. -->

| Before | After |
| --- | --- |
|  |  |

Behaviour changes:

-

### Database migration

- [ ] Version number is free on dev
- [ ] Safe on large tables (indexes built concurrently, no long locks); build time estimated
- [ ] How to roll it back:

## Rollout

<!-- PRs this depends on, merge and deploy order, flags. "None" is fine. -->

## Not proven yet

<!-- What you couldn't test, and how it gets checked after deploy. "Nothing" is fine. -->
