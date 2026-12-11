# MiniClaude Web — Architecture

## System

```mermaid
flowchart LR
  U[Browser] --> W[Next.js on Vercel<br/>UI, Auth.js, server actions]
  W <--> DB[(Postgres on Neon<br/>users, policies, runs, steps,<br/>approvals, audit)]
  DB <--> K[Agent worker<br/>Docker on Fly.io]
  subgraph K2[Worker]
    A[Claude harness<br/>Claude Agent SDK] --> D[Tool dispatcher]
    O[OpenAI harness<br/>own loop, OpenAI SDK] --> D
    D --> P[Policy engine<br/>ALLOW / DENY / ASK]
    D --> T[GitHub tools<br/>read, search, write to branch, open PR]
    R[Reviewer<br/>Claude Agent SDK, read-only]
  end
  K --- K2
  T --> GH[GitHub API<br/>demo repos only]
```

## Run flow

```mermaid
sequenceDiagram
  participant M as Member
  participant W as Web app
  participant DB as Postgres
  participant K as Worker
  participant A as Admin
  M->>W: start run (repo, model, goal)
  W->>DB: insert run (queued)
  K->>DB: claim run (running)
  K->>K: model asks for a tool call
  K->>K: policy decides
  alt ASK
    K->>DB: insert approval, run = waiting_approval
    A->>W: approve
    W->>DB: approval = approved
    K->>DB: sees approval, run = running
  end
  K->>K: reviewer checks diff, agent revises
  K->>DB: run = pr_opened, PR link
  W-->>M: live steps and PR link
```

## Layout

```
src/
  app/                  # Next.js App Router pages and server actions
  policy/               # pure policy engine: rules, matching, decide() (F1-F3)
  runs/                 # run state machine (F4)
  agent/
    dispatch.ts         # provider-neutral tool dispatch (F5)
    tools/              # GitHub tools, written once
    claude/             # Claude Agent SDK harness + reviewer
    openai/             # own loop for OpenAI models
  db/                   # Drizzle schema and queries
  auth/                 # Auth.js config, role checks
worker/                 # worker entry point and Dockerfile
tests/                  # unit, integration; e2e/ for Playwright
```

## Architecture decisions

| # | Decision | Why | Trade-off |
|---|---|---|---|
| AD1 | **The policy engine is pure** (`src/policy/`, no I/O). Approval is a separate step stored in the DB. | Pure functions suit strict TDD, property tests and mutation testing. Same rule as MiniClaude AD4. | Two places to look: the decision and the approval. |
| AD2 | **Precedence deny > ask > allow > default `ASK`.** | Fail safe: an explicit deny is never overridden. Same as MiniClaude AD5. | Narrow denies are needed for exceptions. |
| AD3 | **The agent runs in a long-lived worker, not a Vercel function.** | The Claude Agent SDK runs a Claude Code subprocess with a local filesystem, and an `ASK` can wait minutes for a human. | A second deploy target (Fly.io). |
| AD4 | **Web app and worker talk only through Postgres.** | One source of truth, no extra queue service, and runs survive a page reload. | The worker polls; latency of about a second. |
| AD5 | **The Claude harness has no built-in tools.** `tools: []`, no `allowedTools`, no `acceptEdits` or `bypassPermissions`, so every call reaches `canUseTool`. A `PreToolUse` hook is a second guard. | Calls that are pre-approved never reach `canUseTool`, so pre-approval would bypass the policy. | Our own GitHub tools must cover everything the agent needs. |
| AD6 | **One tool implementation, two harnesses.** Each GitHub tool is written once and exposed as an in-process MCP tool (Claude) and an OpenAI function tool. | The policy and the tools must not drift between providers (F5). | A thin adapter per provider. |
| AD7 | **Deterministic authorization outside the model** (OWASP LLM Excessive Agency): the policy engine, a GitHub token scoped to demo repos, and no tool that can push to the default branch or merge. | Prompt injection from repo content cannot grant itself permissions. | Some legitimate tasks need an admin approval. |
| AD8 | **Tool errors and denials become error tool results**, never exceptions out of the loop. Provider and network errors fail the run. | The model can see the failure and recover. Same as MiniClaude AD6. | Tool bugs can be masked; the audit log records them. |
| AD9 | **Tests and CI never call a real model.** Harnesses are tested with scripted fake models. | Offline, free and deterministic CI. | The fakes can drift from real APIs; a few manual live tests cover that. |
