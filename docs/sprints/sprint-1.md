# Sprint 1 (Dec 10 – Dec 12)

## Goal

A deployed skeleton with CI, sign-in, the TDD-built policy engine, and a worker that runs a
read-only agent end to end.

## Backlog

Each item becomes a GitHub issue with its acceptance criteria from `docs/PRD.md`, assigned to the
[Sprint 1 milestone](https://github.com/shanmeng/miniclaude-web/milestone/1) (due Dec 12).
Sprint 2 items go to the [Sprint 2 milestone](https://github.com/shanmeng/miniclaude-web/milestone/2),
whose plan is written after this sprint's retrospective.

| # | Item | PRD | Notes |
|---|---|---|---|
| 1 | Scaffold, CLAUDE.md, PRD, architecture | — | `617460f` |
| 2 | CI: lint, Prettier, typecheck, unit tests, `npm audit`, Gitleaks, Semgrep | [#1](https://github.com/shanmeng/miniclaude-web/issues/1) | Based on the lecture's workflow (`MiniClaude/docs/p3/course-notes.md`) |
| 3 | Vercel project, preview per PR, production on `main` | — | Needs Vercel account |
| 4 | Rule parsing | F1 | TDD |
| 5 | Decision precedence | F2 | TDD + fast-check |
| 6 | Path and argument matching | F3 | TDD |
| 7 | Neon + Drizzle schema, Auth.js GitHub sign-in, roles | F6 | Needs Neon + GitHub OAuth app |
| 8 | Worker skeleton on Fly.io, read-only GitHub tools, Claude harness | F5, F8 | Needs Fly account, API key, demo-repo PAT |
| 9 | Claude Code setup: skills, hooks, `.mcp.json`, sub-agents | — | Port `/tdd-ac` from MiniClaude |

## Parallel work

Items 4–6 (policy engine) and item 7 (DB + auth) touch different files and run in two git
worktrees at the same time.

## Standups

Async, in `docs/sprints/standups.md`, at least 3 this sprint.

## Retrospective

Written at the end of the sprint in this file.
