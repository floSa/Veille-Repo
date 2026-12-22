# qbcore-framework/qb-core

> **Framework core** for roleplay games on FiveM servers.

## The problem
A roleplay server has to manage players, jobs, items and vehicles, otherwise every team rewrites these basics.

## What it actually does
From the code: the server manages players, commands and the SQL database, the client handles events, loops and the HTML interface, the shared folder provides items, jobs, vehicles and weapons. The README only contains a pointer to the documentation.

## How it is wired
```mermaid
flowchart TD
  FX["fxmanifest.lua"] --> SP["server/player.lua"]
  FX --> CE["client/events.lua"]
  FX --> SM["shared/main.lua"]
  CE --> SE["server/events.lua"]
  SE --> SP
  SP --> SQ["qbcore.sql"]
```

## Trying it
No command documented.

## Cost and gotchas
Free, GPL-3.0. Requires a FiveM server and a SQL database.

## What it is not
It is not a complete game or a turnkey server. Installation is not described in the README.

## Alternatives
None cited in the README.

## For you
Skip: a Lua game server script, unrelated to data or ML.
