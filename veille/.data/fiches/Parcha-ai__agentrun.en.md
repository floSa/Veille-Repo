# Parcha-ai/agentrun

> Open source platform that adds learning, durable execution and a control console to coding agents.

## The problem
An agent repeats the same exploration (API, docs, plan) on every run and you pay for every token; a crash loses the run.

## What it actually does
A server, a store (SQLite or Postgres) and runners on top of Claude Code, Codex, OpenCode or pi. After enough runs, the agent keeps corrections and compiled workflows in a git folder. Runs resume after a crash. Approvals, spending caps, a console, triggers, seven agent templates. Compute provided by Docker, Daytona, E2B, Modal, browser.

## How it is wired
```mermaid
flowchart LR
  A[Console / CLI / API] --> B[Server /v2]
  B --> C[Store SQLite ou Postgres]
  D[Runners] -->|claim runs| C
  D --> E[Hands: dossier de run + computer]
```

## Trying it
```bash
npx @parcha/agentrun
npx @parcha/agentrun agents create --body @agent.json
npx @parcha/agentrun runs start notes --wait --body '{"input": {"content": "..."}}'
```

## Cost and gotchas
Node 24.22.3 or later, macOS or Linux. A model key (OpenRouter, Anthropic, OpenAI) or a ChatGPT login; remote sandboxes are billed by their providers. Anonymous counters, which can be disabled with `AGENTRUN_TELEMETRY=0`.

## What it is not
Not an agent framework: it wraps an existing agent. The cost figures (180 to 6,451 dollars, 0.18 dollars per review) are the authors' own, not verified here. 200 open issues.

## Alternatives
No alternative named in the README, apart from Greptile cited as a paid point of comparison.

## For you
Keep an eye on it: durable execution, cost tracking and per-agent learning address real MLOps needs; wait for the codebase to mature before committing to it.
