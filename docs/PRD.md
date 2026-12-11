# MiniClaude Web — Product Requirements

## 1. Summary

MiniClaude Web runs a coding agent behind one team-owned permission policy, whichever model you
choose. A member picks a GitHub repo, a model (Anthropic or OpenAI) and a goal. Every tool call the
agent makes goes through the same deterministic policy (deny > ask > allow):

- `ALLOW` runs the call.
- `DENY` refuses it with a reason the model can see.
- `ASK` pauses the run until an admin approves or denies it in the browser.

A reviewer agent checks the diff before a pull request opens. The agent can never push to `main` or
merge. Every decision is saved in an audit log.

It is CS 6983 Project 3 and builds on [MiniClaude](https://github.com/shanmeng/MiniClaude), the
terminal agent with a TDD-built permission policy from HW4 and HW5.

## 2. Users and roles

| Role | Can |
|---|---|
| **Admin** | Write the repo's policy, choose allowed models, approve or deny `ASK` calls, read the audit log, invite users. |
| **Member** | Start runs with an allowed model, watch them live, review the resulting PRs. Cannot approve their own `ASK` calls. |
| **Visitor** | Sign in, see the demo page. Cannot start runs until invited. |

Access is checked on the server for every request, never only in the UI.

## 3. Non-goals

- Not a general-purpose IDE or chat app.
- The agent never runs shell commands or pushes to the default branch. It works through a fixed set
  of GitHub tools on a branch it creates.
- It does not govern other vendors' agent products (Claude Code, Codex). It governs the agent it
  runs, with any supported model.
- Runs only on demo repos during grading.

## 4. Features

Features marked **TDD** are built red → green → refactor with the failing test committed first.

### F1. Rule parsing (TDD)

Rule syntax, as stored in a policy:

| Rule | Matches |
|---|---|
| `read_file` | every call to `read_file` |
| `read_file(src/**)` | `read_file` whose `path` matches the glob |
| `create_pr` | every call to `create_pr` |
| `run(npm test)` / `run(git diff:*)` | reserved for a future shell tool: exact command / prefix on a word boundary |

Acceptance criteria:

1. A bare tool name parses to a rule with no argument pattern.
2. `tool(pattern)` parses to a rule with that pattern. `tool(prefix:*)` parses to a prefix rule.
3. A malformed rule (empty name, unbalanced parentheses, unknown tool) is rejected with an error
   that names the rule and its position in the policy.
4. Formatting a parsed rule and parsing it again gives the same rule (property test).

### F2. Decision precedence (TDD)

1. With no rules, every call is `ASK`.
2. A matching `allow` rule makes the call `ALLOW`.
3. A matching `deny` beats `allow` and `ask`. A matching `ask` beats `allow`.
4. The decision does not depend on the order of rules (property test).
5. Adding an `allow` rule never turns a `DENY` into an `ALLOW` (property test).

### F3. Path and argument matching (TDD)

1. Path rules use glob semantics where `**` crosses directories.
2. Paths are normalized before matching: `src/../.env` is checked as `.env`.
3. A path that escapes the repo root (`../x`, absolute paths) is always `DENY`, whatever the rules.
4. Prefix rules match on a word boundary: `git diff:*` matches `git diff --stat`, not `git difftool`.

### F4. Run state machine (TDD)

States: `queued → running → waiting_approval → running → reviewing → pr_opened`, plus the terminal
states `denied`, `expired`, `failed` and `cancelled`.

1. Only the transitions above are allowed. Any other transition is rejected.
2. An `ASK` moves the run to `waiting_approval` and records a pending approval.
3. An approval older than 30 minutes is `expired`, and the call counts as denied.
4. A member cannot approve an approval for their own run.

### F5. Provider-neutral tool dispatch (TDD)

1. The Claude harness and the OpenAI harness call the same dispatcher for every tool call.
2. The same tool call gets the same decision from either harness (property test).
3. `DENY` and tool errors become an error tool result. They never crash the run.

### F6. Sign-in, roles and invites

1. Sign in with GitHub (Auth.js). The first user becomes admin.
2. Only invited GitHub users can start runs. Others see the demo page.
3. Every server action checks the role. A member calling an admin action gets 403.

### F7. Policy editor

1. An admin edits the policy as JSON (`{"allow": [], "ask": [], "deny": []}`) with per-rule errors
   from F1.
2. A "try it" box shows the decision and the deciding rule for a sample tool call.
3. Every saved version is kept, and the audit log shows who changed it.

### F8. Runs and live progress

1. A member starts a run with a repo, an allowed model and a goal.
2. The run page shows each step (model text, tool call, decision, result) as it happens.
3. Runs are capped by max turns and by a per-user daily limit.

### F9. Approvals

1. Admins see pending approvals with the tool, its input and the deciding rule.
2. Approve resumes the run. Deny returns an error tool result to the model.

### F10. Reviewer and pull request

1. Before opening a PR, a reviewer agent (Claude Agent SDK, read-only tools) checks the diff
   against the goal. The coding agent revises, for at most 2 rounds.
2. The agent opens a PR on its own branch with the run summary and an AI-disclosure block. It has no
   tool to push to the default branch or merge.

### F11. Model choice (stretch)

1. An admin enables models per repo. A member picks one of the enabled models.
2. Claude models run on the Claude Agent SDK. OpenAI models run on our own loop. Both use F5.

### F12. Audit log

1. Every decision, approval, policy change and PR is recorded with the user, model and time.
2. Admins can filter the log by run, model and decision.

## 5. Quality and security

- Coverage: 70%+ overall, 90%+ on `src/policy/`.
- Mutation testing (Stryker) on `src/policy/` with a score threshold in CI.
- Security Definition of Done: see `CLAUDE.md`.
- Tests and CI use scripted fake models and never call a real API.

## 6. Success metrics

- Production URL on Vercel, CI green on `main` with all 8 stages.
- Demo: a member starts a run, an `ASK` pauses it, the admin approves, the reviewer passes, and a PR
  appears on the demo repo.
