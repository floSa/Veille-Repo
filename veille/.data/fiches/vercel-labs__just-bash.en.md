# vercel-labs/just-bash

> **Simulated bash environment** with a virtual file system, intended for AI agents.

## The problem
Giving an agent a real shell exposes the machine to uncontrolled commands.

## What it actually does
The `just-bash` package simulates bash on a virtual file system.
The pnpm monorepo also contains examples: a bash agent, a CJS consumer, a website.
According to the code architecture, a `just-bash-executor` package adds tool execution.
A `THREAT_MODEL.md` file frames security.

## How it is wired
```mermaid
flowchart TD
  WS["pnpm-workspace.yaml"] --> JB["packages/just-bash"]
  EXE["packages/just-bash-executor"] --> JB
  AGT["examples/bash-agent"] --> JB
  WEB["examples/website"] --> JB
  SC["scripts/ sécurité"] --> JB
  TM["THREAT_MODEL.md"] --> JB
```

## Trying it
No command documented in this README; see the one for the `packages/just-bash` package.

## Cost and gotchas
No licence detected by GitHub: check before any use.
352 open issues.

## What it is not
Not a real bash: it is a simulation.
The root README documents neither the supported commands nor the limits of the isolation.

## Alternatives
No alternative named in the README.

## For you
Worth watching: a simulated shell is an interesting option for equipping an agent without a container, to be validated after reading the threat model.
