# maddada/Ghostex

> A cross-platform **workspace** for driving several coding agents from a single application.

## The problem
Agents launched in separate terminals get lost, and they are hard to follow remotely.

## What it actually does
Chat and terminal views, switching agents on the fly and agents that drive other agents.
Optional VS Code IDE, Chromium browser, worktrees, scheduled automations and session search.
Remote machines by code or SSH, mobile apps, tracking of Claude and Codex limits.

## How it is wired
```mermaid
flowchart TD
  D["apps/desktop"] --> CH["gx-chat-core"]
  D --> CO["gx-core"]
  D --> G[".dependencies/ghostty"]
  D --> S["server/src"]
  M["apps/mobile"] --> PR["server/push-relay"]
  S --> COL["server/collab"]
  S --> SH["server/share-relay"]
```

## Trying it
```bash
brew install ghostex
yay -S ghostex-bin
```
Windows: `irm https://ghostex.dev/install.ps1 | iex`.

## Cost and gotchas
Agent subscriptions remain at your expense. The Windows script install bypasses the SmartScreen warning: read it before running. The iOS version goes through Discord.

## What it is not
Not an agent or a model: it orchestrates the ones you have. The comparison table is the author's.

## Alternatives
- cmux: cited as a comparison, macOS only according to the table.

## For you
Worth trying if you run several agents in parallel, especially on Linux; watch the solidity of a single-maintainer project.
