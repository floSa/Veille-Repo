# BytePioneer-AI/codex-host

> Single interface to drive Codex, Claude Code and twenty other coding agents, locally, on web and on mobile.

## The problem
Each coding agent has its own window, sessions and history. Delegating from one agent to another or from one machine to another is done by hand.

## What it actually does
A single local service synchronizes sessions, delegation trees and approvals between a Tauri app, the official Codex Desktop (extended without modifying its installer), a web client and a mobile client (Android APK, iOS PWA). Features: `#` to delegate subtasks to other agents, group discussions with shared memory and `@mention`, relay between machines (LAN, Tailscale, self-hostable encrypted relay), Git diff review.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A[Service local codexhost] --> B[App Tauri]
  A --> C[Codex Desktop enrichi]
  A --> D[Web UI]
  A --> E[Mobile APK PWA]
  A --> F[CLI des agents officiels]
  A --> G[Autres machines en maillage]
```

## Trying it
```bash
npm install -g @codexhost/cli
codexhost
codexhost web
codexhost status
```

## Cost and gotchas
Free, no model credits: you need your own CLIs and subscriptions already connected. Node 22.19+ or 24, Rust to build. 139 open issues.

## What it is not
Not an agent or a model reseller. Windows remote control is experimental; SSH access requires the same version on both sides.

## Alternatives
No alternative cited in the README (the official Codex Desktop is the extended base, not a substitute).

## For you
Worth watching: useful if you run several coding agents on several machines, but a five-month-old project under LGPL; test it before depending on it.
