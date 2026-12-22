# opentibiabr/canary

> OpenTibia MMORPG **server emulator** in C++ and Lua, for its community.

## The problem
Running your own Tibia-compatible server requires an engine, scripts and a database.
Assembling these pieces by hand is slow.

## What it actually does
The C++20 server handles the game, creatures and items, and exposes a Lua API for datapacks.
It persists to MariaDB and provides a Docker startup with a MyAAC site and login service.
Automated tests and development tools are included.

## How it is wired
```mermaid
flowchart TD
  M["canary_server.cpp"] --> G["src/game"]
  G --> CR["src/creatures"]
  G --> L["src/lua"]
  M --> IO["src/io"]
  IO --> SQL["schema.sql"]
  L --> DP["data et datapacks"]
  T["tests"] --> G
```

## Trying it
```bash
cp .env.dist .env
docker compose up -d --build
```
From the `docker` folder.

## Cost and gotchas
The quickstart is meant for local or LAN use: do not expose it with the default accounts.
A compatible game client has to be set up separately.

## What it is not
It is not an official Tibia server.
Nightly builds may contain unstable behaviour.

## Alternatives
No alternative named in the README.

## For you
Skip: a game server, unrelated to data or AI.
