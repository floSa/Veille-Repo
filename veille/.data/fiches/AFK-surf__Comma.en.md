# AFK-surf/Comma

> Open source personal agent that turns your requests into persistent tasks, run in a loop until they are done.

## The problem
Agents tied to a single conversation lose context and work from one device to another, and stop when you close the session.

## What it actually does
Turns requests into tasks tracked on a board (in progress, to validate, done). Each task runs in its own agent loop. "Loops" watch your mailbox, repository or feeds. Can drive Codex, Claude Code, Pi or Kimi on your Mac. Elixir runtime, with properties verified in Lean and TLA+.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart LR
    U["Chat et appareils"] --> T["Tâches"]
    T --> A["Agents Elixir"]
    A --> M["Modèle via ta clé"]
    A --> S["Salix sur ton Mac"]
    A --> D[("PostgreSQL Redis MinIO ClickHouse")]
```

## Trying it
```sh
cp .env.example .env
docker compose up -d --build
pnpm install
make dev
```

## Cost and gotchas
Heavy stack: PostgreSQL, Redis, MinIO, ClickHouse, Mailpit, long first build. Model calls are billed by your provider. Public access: HTTPS reverse proxy and a real SMTP server; some features (meetings, agent VMs) require runtimes that are not in the repository.

## What it is not
Not a simple agent script: it is a full platform. Formal verification does not prove the quality of the model's answers, only that the runtime follows its rules.

## Alternatives
No named alternative; Codex and Claude Code are agents it orchestrates.

## For you
Worth watching: the persistent-task approach and formal verification are interesting for agent MLOps, but the stack is heavy and the repository is two months old.
