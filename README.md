# MiniClaude Web

**One permission policy, any model.** A coding agent that works on your GitHub repo behind one
team-owned permission policy, whether it runs on an Anthropic or an OpenAI model.

> Status: Sprint 1, in progress. CS 6983 Project 3, building on
> [MiniClaude](https://github.com/shanmeng/MiniClaude) (HW4/HW5).

## How it works

1. A member picks a repo, a model and a goal.
2. Every tool call the agent makes goes through the policy: deny > ask > allow.
   `ASK` pauses the run until an admin approves it in the browser.
3. A reviewer agent checks the diff, and the agent opens a pull request. It can never push to
   `main` or merge.
4. Every decision is saved in an audit log.

See [docs/architecture.md](docs/architecture.md) for the diagrams and decisions.

## Local setup

```bash
npm install
cp .env.example .env.local   # fill in the values
npm run dev                  # http://localhost:3000
```

## Docs

- [Product requirements](docs/PRD.md)
- [Architecture and decisions](docs/architecture.md)
- [Sprint 1](docs/sprints/sprint-1.md)
- [CLAUDE.md](CLAUDE.md)
