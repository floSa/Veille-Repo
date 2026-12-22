# LandSandBoat/server

> **Open source server emulator for the online game Final Fantasy XI.**

## The problem
Players want to host and modify their own FFXI server.
The official server cannot be modified.

## What it actually does
A C++ engine handles map and world and loads the game logic written in Lua.
The data comes from YAML files and SQL tables, with migrations.
Modules add custom variants.

## How it is wired
```mermaid
flowchart TD
  CMN["src/common"] --> MAP["src/map"]
  CMN --> WLD["src/world"]
  ZON["scripts/zones"] --> MAP
  MOD["modules"] --> MAP
  SQL["sql"] --> MAP
  TLS["tools - migrations"] --> SQL
```

## Trying it
No command documented in the README; follow the getting started guide on the wiki.

## Cost and gotchas
C++ compilation and a MariaDB database to operate.
The list of what works is on the wiki: the emulation is not complete.

## What it is not
Neither the game nor its client.
Not a product authorised by the publisher, as far as we know not documented in the README.

## Alternatives
None named in the README.

## For you
Skip: game server emulation, unrelated to your topics.
