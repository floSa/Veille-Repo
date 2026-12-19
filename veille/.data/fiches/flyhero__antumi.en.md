# flyhero/antumi

> Desktop app that turns Claude Code or Codex into named, persistent agents with memory and permissions.

## The problem
A command-line agent answers and then forgets itself: without a fixed identity or memory, it cannot keep watch, receive tasks or reply to colleagues.

## What it actually does
Each agent has instructions, a memory, a permission mode and a permanent session. It picks up tasks from GitHub, Jira or Linear, runs on a schedule, and replies on Feishu, DingTalk or Slack. Delegation by `@`, teams, discussion groups, account switching when the quota runs out. Data in `~/.antumi/`.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A[Sources: GitHub / Jira / Linear] --> B[Antumi backend 127.0.0.1]
  C[Chat: Slack / Feishu] --> B
  B --> D[Agent avec mémoire et permissions]
  D --> E[CLI: Claude Code / Codex]
  E --> F[Worktree + revue]
```

## Trying it
```bash
git clone https://github.com/flyhero/antumi.git
cd antumi
pnpm install
ANTUMI_HOME=~/.antumi-demo pnpm dev
```

## Cost and gotchas
At least one agent CLI must be installed and signed in. Node 22.14+ and pnpm 12 for the source. The "allow everything" mode applies to unattended runs. The computer must stay awake. Documentation is in Chinese first.

## What it is not
Not a new agent: it drives your existing CLIs. The README warns that routing a subscription account through a proxy may violate the terms of use. AGPL-3.0, except the plugin SDK, which is MIT.

## Alternatives
No alternative named in the README.

## For you
Worth watching: coordinating several agents with permissions and memory is instructive; the AGPL license and a single maintainer call for caution.
