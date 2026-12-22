# traycerai/traycer

> **Orchestration app** for running code agents in parallel, for teams using several AI subscriptions.

## The problem
Juggling Claude Code, Codex or Cursor loses context at every switch. Having one agent review another is done by hand.

## What it actually does
You connect your existing subscriptions or Traycer's inference, and launch several agents.
Context is shared when you change models, and agents can write to each other.
Shared boards, tickets and cross-device sync support teamwork.

## How it is wired
```mermaid
flowchart TD
  D["clients/desktop"] --> G["clients/gui-app"]
  G --> S["clients/shared"]
  M["clients/mobile"] --> S
  C["clients/traycer-cli"] --> S
  S --> P["protocol/src"]
  SN["protocol/scripts"] --> P
  NX["nx.json"] --> G
```

## Trying it
No command documented in the README: you download the installer (.dmg, .AppImage, .deb, .rpm or .exe).

## Cost and gotchas
Provider subscriptions remain your expense. Privacy mode is only on by default for Team plans; when off, prompts may be logged. Sentry and PostHog may be active.

## What it is not
Not a model or a code agent on its own. An agent's ability to read or write to another depends on the host and the environment. The repository's MIT licence does not say the hosted services are free.

## Alternatives
No alternative orchestrator named in the README; only the compatible agents are listed.

## For you
Worth watching if you chain several code agents: the shared-context idea deserves a try, after setting up privacy.
