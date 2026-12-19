# microsoft/TokenEconomizer

> Plugin for coding agents that reduces their cost by learning from a repository's past sessions.

## The problem
A coding agent re-pays on every turn for its instructions, all its loaded tools and the history. It also rediscovers the same facts and falls back into the same failure loops.

## What it actually does
Three mechanisms: "micro-skills" (repository facts injected at startup after three confirmations), pruning of never-used tools via the agent's settings, and a guardrail that redirects a stuck turn (one judge, a single retry by default). Micro-skills are disabled by default. Data stays in `~/.tokeneconomizer`. The README claims 18.4 to 30.9% lower cost on SWE-Bench (the authors' measurement).

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  S["Sessions de l'agent"] --> L["~/.tokeneconomizer"]
  L --> M["Micro-skills"]
  L --> T["Tool pruning"]
  L --> G["Loop guard"]
  M --> A["Agent (Claude Code, Codex, Copilot CLI, Pi)"]
  T --> A
  G --> A
```

## Trying it
```bash
git clone https://github.com/microsoft/TokenEconomizer.git
claude plugin marketplace add "$PWD/TokenEconomizer"
claude plugin install tokeneconomizer@tokeneconomizer
```
Then `/tokeneconomizer:status` in `claude`.

## Cost and gotchas
No API key of its own, but the judge and the fact proposer go through your agent, so on your plan. Python 3.10 or later in the `PATH`. The README provided is truncated: the rest (limits, hosts) was not read.

## What it is not
It is not a proxy nor a model change: the agent stays intact. Pruning does not work on every host (not available on Pi, Cursor, opencode, etc.). Gains come after several sessions in the same repository.

## Alternatives
No alternative named in the README provided.

## For you
Worth watching: the idea is useful if you pay for a coding agent daily, but the figures are the authors' own and setting it up requires measuring on your own repositories.
