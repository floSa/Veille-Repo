# truefoundry/trueforge

> Ready-to-use agent harness: execution loop, MCP tools, sandbox, UI and TypeScript SDK.

## The problem
Writing an agent is easy, running it properly is not: streaming, persistent sessions, tool servers, sandbox, human approvals and an interface.

## What it actually does
Runs the agent loop (model calls, MCP tools, `SKILL.md` skills, approvals, context compaction, sub-agents) and exposes it as a chat interface, an HTTP API with a TypeScript SDK, and an embeddable UI. Local mode (one process, SQLite) or hosted (Postgres and Redis, Docker Compose, Helm, Railway). The sandbox currently goes through Daytona.

## How it is wired
Simplified diagram based on the card, no diagram provided.
```mermaid
flowchart LR
  UI["Chat UI / UI SDK"] --> API["API HTTP + SDK TypeScript"]
  API --> H["Harnais TrueForge"]
  H --> M["Fournisseurs de modèles"]
  H --> T["Serveurs MCP + skills"]
  H --> SB["Sandbox (Daytona)"]
  H --> DB[("SQLite ou Postgres + Redis")]
```

## Trying it
```bash
npx @truefoundry/trueforge@latest
```

## Cost and gotchas
A model provider key is at your expense. The sandbox assumes a Daytona account. Local mode has no login: localhost only, never expose it.

## What it is not
Not a prompt framework: it is a complete server. The benchmark against Claude Managed Agents and deepagents is published by the vendor, not verified here.

## Alternatives
deepagents and Claude Managed Agents: cited as points of comparison in the README, with no further detail.

## For you
Watch: useful if you want to deploy agents as a team without recoding everything, to be tested after reading the hosted documentation.
