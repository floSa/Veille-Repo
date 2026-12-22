# MoonshotAI/kimi-code

> **Moonshot AI's terminal coding agent, connected to Kimi or other providers.**

## The problem
Delegating code reading, editing and commands to a model requires a tooled agent in the terminal.

## What it actually does
Reads and edits code, runs commands, searches the web, accepts videos, configures MCP servers, installs plugins, delegates to sub-agents, executes hooks and integrates with editors via ACP.

## How it is wired
```mermaid
flowchart TD
  cli["apps/kimi-code"] --> core["packages/agent-core-v2"]
  desk["apps/desktop"] --> client["packages/app-client"]
  vs["apps/vscode"] --> client
  client --> server["packages/kap-server"]
  server --> core
  e2e["tests/e2e"] --> cli
```

## Trying it
```bash
curl -fsSL https://code.kimi.com/kimi-code/install.sh | bash
kimi --version
cd your-project
kimi
```

## Cost and gotchas
Kimi Code account or Moonshot key on first launch; your code goes to the chosen provider. The installer runs from the network. Development: Node 24.15. 1,792 open issues.

## What it is not
Not a local model. Recent repository, created in May 2026.

## Alternatives
No alternative named in the README.

## For you
Watch it: interesting to compare with your current agent, especially for hooks and ACP, after reviewing the data policy.
