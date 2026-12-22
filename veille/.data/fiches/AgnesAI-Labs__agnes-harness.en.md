# AgnesAI-Labs/agnes-harness

> A plugin-based **harness for business agents**, for teams deploying AI at client sites.

## The problem
Each agent deployment differs in systems, approvals and screens, and ends up forked.

## What it actually does
Tools, loops, model adapters, panels and Skills are plugins. Persistent sessions shared between Web, CLI and SDK, command approval, call tracing, updates without breaking sessions.

## How it is wired
```mermaid
flowchart TD
  E["agnes.mjs"] --> CLI["packages/cli"]
  CLI --> H["packages/host"]
  W["packages/web"] --> H
  H --> C["packages/core"]
  C --> B["packages/base"]
  T["templates"] --> H
```

## Trying it
```bash
mise trust
mise install
mise exec -- node tools/toolchain/run.mjs install --frozen-lockfile
mise exec -- node tools/toolchain/run.mjs --filter @agnes/cli build:local
mise exec -- node agnes.mjs serve
```

## Cost and gotchas
Node 24.10 or later, build from source, billable model calls. Backend plugins run without a sandbox.

## What it is not
Not production-ready and not a hosted service. The MHS device protocol is still being integrated.

## Alternatives
No alternative named in the README.

## For you
Watch it: the ideas of frozen sessions and traceable approvals are interesting, but it is a pre-alpha.
