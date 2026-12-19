# e2e-inc/e2e

> End-to-end web and mobile testing framework where an agent reaches a goal described in natural language.

## The problem
UI tests break with every selector change, and writing scenarios is slow.

## What it actually does
A test describes a goal (`agent.act`), then verifies it with classic locators and assertions. The actions of an `act` are recorded in `.e2e/cache/` and replayed in CI without any model call, with `--strict-cache`. Web via Chromium over CDP, Firefox and WebKit via Playwright, mobile via simulators. An MCP server (`npx e2e mcp`) to drive the app from a coding agent. Claude Code, Codex or Copilot subscriptions can be used without a separate key.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  T["tests/*.e2e.ts"] --> RUN["e2e SDK et runner"]
  RUN --> AG["agent.act"]
  AG --> CACHE[".e2e/cache"]
  RUN --> WEB["@e2e-dev/web"]
  RUN --> MOB["@e2e-dev/mobile"]
  MCP["npx e2e mcp"] --> RUN
```

## Trying it
```bash
npx e2e init
npx e2e run --strict-cache
npx e2e mcp
```

## Cost and gotchas
`agent.assert`, `agent.waitFor` and `agent.extract` call the model on every run with the built-in agent. Anonymous telemetry (can be disabled with `npx e2e telemetry disable`). APIs still unstable before 1.0. Hosted browser providers possibly paid.

## What it is not
Not deterministic by default: without cache replay, agent steps depend on a model. Not a model testing tool.

## Alternatives
- Playwright: it runs Firefox and WebKit for this project, so it is not a direct replacement but the basis of part of the engine.

## For you
Watch: interesting for testing the interfaces of AI applications; wait for 1.0 before building a critical CI on it.
