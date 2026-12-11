# CLAUDE.md

Guidance for Claude Code in this repository.

## Project context

MiniClaude Web runs a coding agent behind one team-owned permission policy, whichever model you
choose (Anthropic or OpenAI). It is CS 6983 Project 3 and builds on
[MiniClaude](https://github.com/shanmeng/MiniClaude) (HW4/HW5). Read the requirements and
architecture before designing any feature:

@docs/PRD.md
@docs/architecture.md
@AGENTS.md

**Current state:** Sprint 1 started. Next.js scaffold and project docs only; no features yet. See
`docs/sprints/sprint-1.md`. Update this line when a feature lands.

## Tech stack

| Area | Choice |
|---|---|
| App | Next.js 16 (App Router), React 19, TypeScript strict, Tailwind 4 |
| Database | Postgres on Neon, Drizzle ORM |
| Auth | Auth.js with GitHub sign-in |
| Agent | Claude Agent SDK (Claude models, reviewer); OpenAI SDK with our own loop (OpenAI models) |
| Deploy | Vercel (web, preview per PR), Fly.io (worker container) |
| Tests | Vitest (unit + integration), Playwright (E2E), fast-check, Stryker |

## Commands

```bash
npm install
npm run dev        # http://localhost:3000
npm run lint             # ESLint (with eslint-config-prettier)
npm run format           # Prettier --write; format:check in CI
npm run typecheck        # next typegen (route types) + tsc --noEmit
npm test                 # Vitest
npm run test:coverage    # Vitest + v8 coverage, 70% thresholds
npm run build
```

Add each new script here when it lands (e2e, mutation).

CI (`.github/workflows/ci.yml`) runs on every push and PR to `main`: lint, format check,
typecheck, tests with coverage, `npm audit --audit-level=high`, Gitleaks and Semgrep.

**Done means:** lint, format check, typecheck and tests green in CI, and the security checklist
below holds.

## Coding conventions

- TypeScript strict. No `any` and no `@ts-ignore` without a comment explaining why.
- `src/policy/` is pure: no I/O, no `Date.now()`, no imports from `db/`, `agent/` or `app/`.
- Validate every input that crosses a boundary (form data, JSON policies, tool inputs, model
  output) with zod.
- Server-only code (DB, secrets, GitHub token) never ships to the client: use `import "server-only"`.
- Check the user's role in every server action and route handler, not only in the UI.
- Names: `camelCase` for functions and variables, `PascalCase` for types and components,
  `kebab-case` for files. Tool names are `snake_case` (`read_file`).
- Comments only for a non-obvious *why*.

## Testing strategy

- **Offline by default.** Unit and integration tests never call a model API. Harnesses use scripted
  fake models.
- **Layout.** `tests/` mirrors `src/` (`src/policy/decide.ts` → `tests/policy/decide.test.ts`).
  Playwright specs live in `tests/e2e/`.
- **One behavior per test**, named for the behavior: `deny rule beats allow rule`. Each PRD
  acceptance criterion maps to at least one test, tagged with its ID (`// F2-AC3`).
- **TDD for features marked TDD in the PRD**, one acceptance criterion at a time:
  1. **Red:** write the failing test only, run it, confirm it fails for the right reason, commit
     `test(<scope>): red - <criterion>`.
  2. **Green:** the minimum code to pass, full suite green, commit
     `feat(<scope>): green - <criterion>`.
  3. **Refactor:** clean up with tests green, commit `refactor(<scope>): <what>`, or skip.

## Git workflow

- Branch per GitHub issue: `feat/<issue>-<slug>`, `fix/<issue>-<slug>`. PRs into `main`; never
  commit to `main` directly after the first commit.
- Conventional Commits: `feat`, `fix`, `test`, `refactor`, `docs`, `chore`, `ci`.
- **Show the staged diff summary and the commit message, then wait for explicit approval before
  every commit.** Approval for one commit does not cover the next.
- Every PR has a C.L.E.A.R. review and an AI-disclosure block (% AI-generated, tool, human review).
- Never `git push --force`, rewrite published history, or merge a PR. The human pushes and merges.

## Security

Definition of Done for every feature:

- [ ] No secret in code, logs, client bundles or test fixtures. Secrets live in `.env.local`
      (gitignored), Vercel and Fly secrets. Gitleaks passes.
- [ ] Every new input is validated with zod at the boundary.
- [ ] Every new server action or route checks the role (F6), with a test for the forbidden case.
- [ ] No new tool or code path lets the agent push to the default branch, merge, or run a shell.
- [ ] `npm audit --audit-level=high` passes.

OWASP awareness (Web Top 10 2021 IDs; LLM Top 10 2026 IDs as given in the "Agent Authority"
lecture, others by name), and where this project handles each:

| Risk | Where it applies here | Control |
|---|---|---|
| Broken access control (A01) | Members approving their own calls, visitors starting runs | Role checks in every server action (F6, F4-AC4) |
| Injection (A03) / Prompt injection (LLM01) | Repo content steering the agent | The model never decides permissions: the policy engine does (AD7) |
| Excessive agency (LLM03) | The agent's tools | No shell, no push to default branch, no merge; demo-scoped GitHub token (AD5, AD7) |
| Sensitive information disclosure | Keys, tokens, `.env` in demo repos | Server-only secrets; `read_file(.env*)` denied in the default policy |
| Unbounded consumption | API cost | Invite-only runs, max turns, per-user daily cap, provider spending limits |
| Vulnerable components (A06) | npm dependencies | `npm audit` and Dependabot in CI |
| Security misconfiguration (A05) | Auth callbacks, env vars | `.env.example` lists every variable; no secrets in `NEXT_PUBLIC_*` |

## Don'ts

- Don't read, print or edit `.env*` files other than `.env.example`.
- Don't call a real model API in tests or CI.
- Don't add dependencies without asking first.
- Don't give the agent a shell tool or any tool that writes to the default branch.
