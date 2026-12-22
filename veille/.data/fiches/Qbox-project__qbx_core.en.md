# Qbox-project/qbx_core

> **Framework core** for FiveM roleplay servers, successor to qb-core.

## The problem
A FiveM server has to manage characters, jobs, gangs, queues and vehicles.

## What it actually does
Provides multicharacter, multiple jobs and gangs, a queue and persistent vehicles.
Exposes an API through exports, plus hook and logging modules.
Offers a compatibility bridge with QB resources.

## How it is wired
```mermaid
flowchart TD
  FX["fxmanifest.lua"] --> SM["server/main.lua"]
  FX --> CM["client/main.lua"]
  SM --> SP["server/player.lua"]
  SP --> ST["storage/players.lua"]
  ST --> DB["qbx_core.sql"]
  BR["bridge/qb"] --> SM
```

## Trying it
No documented commands.

## Cost and gotchas
Depends on oxmysql, ox_lib and ox_inventory, plus a FiveM server.
The README advises against modifying the core outside configuration.

## What it is not
Not a turnkey server.
Not usable outside FiveM.

## Alternatives
- qb-core: the framework this one succeeds.

## For you
Skip: Lua for game servers, outside your scope.
