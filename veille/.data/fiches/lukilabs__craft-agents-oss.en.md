# lukilabs/craft-agents-oss

> **A desktop application for driving AI agents** across multiple sessions, connected to APIs and MCP servers.

## The problem
Working with several agents in a terminal makes tracking sessions and plugging in tools painful.
Configuring MCP by hand is tedious.

## What it actually does
Electron interface with a session inbox, statuses, multi-file diff and three permission levels.
Built on the Claude Agent SDK and the Pi SDK; connects to MCP servers, REST APIs and local files.
Can run as a remote server with a thin client, and offers a CLI for scripts and CI.
Automations create sessions on events or on a schedule.

## How it is wired
```mermaid
flowchart TD
  el["apps/electron"] --> ui["packages/ui"]
  el --> sh["packages/shared"]
  cli["apps/cli"] --> sc["packages/server-core"]
  sc --> sh
  sc --> st["packages/session-tools-core"]
  sc --> pi["packages/pi-agent-server"]
```

## Trying it
```bash
git clone https://github.com/craft-ai-agents/craft-agents-oss.git
cd craft-agents-oss
bun install
bun run electron:start
```

## Cost and gotchas
Provider key or subscription is on you; Ollama works without a key. Google connections require creating your own OAuth credentials.
The `allow-all` mode approves everything, and it is the default for the `run` command.

## What it is not
It is not a model or an agent framework to embed in your code.
"Craft" is a registered trademark: forks do not take the name.

## Alternatives
No direct alternative named in the README; it cites Claude Code as the reference experience.

## For you
Worth watching: a relevant trial if you juggle several agents and sources, but 552 open issues call for caution.
