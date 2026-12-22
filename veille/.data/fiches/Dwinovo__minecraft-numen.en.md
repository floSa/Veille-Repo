# Dwinovo/minecraft-numen

> Minecraft mod where an LLM agent plays as a player and carries out tasks asked in natural language.

## The problem
Embodied agents driving Minecraft often require external tooling. One tool call per action is expensive and remains slow.

## What it actually does
The model writes sandboxed Lua programs that chain atomic actions (movement, mining, building), dozens of steps per call.
It accepts the OpenAI and Anthropic protocols, and can run as an MCP server driven by Claude Code, Codex or Cursor.
Plugins extend the Lua API to other mods.

## How it is wired
```mermaid
flowchart TD
  UI["ui"] --> AG["agent"]
  MC["mcp"] --> AG
  AG --> AI["ai - clients LLM"]
  AG --> LU["lua - bac à sable"]
  LU --> PM["plugins/minecraft"]
  AG --> DB["db"]
  FB["numen-api/fabric"] --> CM["numen-api/common"]
```

## Trying it
No documented command: install the "Numen" mod from CurseForge, open the panel (`G` or `N` depending on the version), enter an API key and summon an agent.

## Cost and gotchas
Minecraft, Fabric, Forge or NeoForge and Java 17 to 25 depending on the version. Each player pays for their tokens; in MCP mode, consumption goes to the external client and the persona is not passed on.

## What it is not
Neither an agent benchmark nor a standalone library. No success measurements are published.

## Alternatives
No alternative named in the README.

## For you
Watch it: the idea of having the model write Lua code rather than chain tool calls carries over to agent design.
