# egoist/kero

> **Terminal for coding agents**, which keeps sessions alive and shows their status.

## The problem
Running several agents in parallel forces you to watch windows and loses sessions on close.

## What it actually does
Sessions run in a `kerod` daemon that survives closing the application.
A sidebar groups them by project with their status: working, waiting, done, error.
The `kero` CLI lets an agent create, drive and read sessions, including on remote hosts over SSH or Tailscale. Rendered by libghostty.

## How it is wired
```mermaid
flowchart TD
  ui["app.go"] --> client["internal/client"]
  cli["internal/cli"] --> client
  client --> daemon["internal/daemon/daemon.go"]
  daemon --> session["session.go"]
  daemon --> wt["worktree.go"]
  session --> detect["internal/detect"]
  remote["cmd/kero-server"] --> daemon
```

## Trying it
```bash
kero new -n fix-login -- claude
curl -fsSL https://github.com/egoist/kero/releases/latest/download/install-server.sh | sh
```
The second one installs the server on a remote machine.

## Cost and gotchas
Free; the agents you launch (Claude Code, Codex) keep their own billing.
The remote install runs a downloaded script: read it first.

## What it is not
It is not an agent or a task orchestrator: it is the terminal that hosts them.
Project from July 2026, still young.

## Alternatives
- Rex: Mitchell Hashimoto's native terminal and multiplexer with persistent sessions.
- Herdr: terminal multiplexer with agent status detection.

## For you
Worth trying if you run several coding agents on a remote machine, as it covers status tracking and persistence.
