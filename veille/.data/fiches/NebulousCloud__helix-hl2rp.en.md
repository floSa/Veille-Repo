# NebulousCloud/helix-hl2rp

> **Half-Life 2 roleplay schema** for the Helix framework, intended for server administrators.

## The problem
Helix provides the framework, but not the universe, the factions or the items.

## What it actually does
`sh_schema.lua` declares factions (citizens, police, OTA), classes and items.
Hooks and entities (combine lock, force field) add server and client behaviour.

## How it is wired
```mermaid
flowchart TD
  INIT["gamemode/init.lua"] --> SCH["schema/sh_schema.lua"]
  SCH --> FAC["schema/factions"]
  SCH --> ITM["schema/items"]
  SCH --> HK["schema/sv_hooks.lua"]
  ENT["entities"] --> HK
  PLG["plugins/writing"] --> SCH
```

## Trying it
No documented commands.

## Cost and gotchas
Requires the Helix framework and a game server; the details are not documented.

## What it is not
Not a standalone gamemode.
Last push in 2024.

## Alternatives
Not documented.

## For you
Skip: game server Lua scripts, unrelated to your work.
