# pablodelucca/pixel-agents

> **A pixel-art office that animates your Claude Code agents**, in VS Code or the browser.

## The problem
With several agents in terminals, you cannot see which one is working or which one is waiting for permission.

## What it actually does
Claude hooks send events to a local server that animates one character per agent; failing that, it reads the JSONL transcripts.
Alerts on waits, shows sub-agents and teams, office editor.
Built-in terminal in standalone mode.

## How it is wired
```mermaid
flowchart TD
  HK["claudeHookInstaller.ts"] --> HE["hookEventHandler.ts"]
  HE --> AR["agentRuntime.ts"]
  AR --> SV["server.ts"]
  SV --> WS["webSocketTransport.ts"]
  WS --> OF["officeState.ts"]
  OF --> CV["OfficeCanvas.tsx"]
```

## Trying it
```bash
cd /path/to/your/project
npx pixel-agents
```

## Cost and gotchas
Claude Code and Node 20 required. Installing the hooks modifies `~/.claude/settings.json`.
The URL with its token is a secret; avoid `0.0.0.0` and the option that skips permissions.

## What it is not
It is not yet an orchestrator: task handoff and teams are on a roadmap.
Only Claude Code is supported today.

## Alternatives
No alternative named in the README.

## For you
Watch: pleasant for following several agent sessions, but the gain stays visual as long as orchestration does not exist.
