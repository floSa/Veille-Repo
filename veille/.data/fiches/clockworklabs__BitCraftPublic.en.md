# clockworklabs/BitCraftPublic

> Complete code of the BitCraft MMORPG: Unity client, SpacetimeDB server in Rust, and services.

## The problem
Studying how a real MMORPG is built on a reactive database is hard without public source code.

## What it actually does
The repository contains the Unity client (2022.3.62f2), the server as SpacetimeDB modules written in Rust (data in tables, logic in reducers), and services: authentication, relay, world map, NPC behavior, test bots. It is not connected to the official servers.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A["Client Unity (Assets/)"] --> B["RelayServer/"]
  B --> C["BitCraftServer/ (SpacetimeDB, Rust)"]
  D["ApiServer/"] --> C
  E["BotClient/"] --> C
  F["MobMonitorClient/"] --> C
```

## Trying it
No command in the README: see DEVELOP.md for prerequisites and steps.

## Cost and gotchas
Free, but the README does not quantify machine prerequisites. Paid Unity packages are not redistributed: the game runs with fallback solutions. Unity 2022.3.62f2 is required.

## What it is not
Not a game server to operate: running competing servers is forbidden. Art assets, music and intellectual property cannot be used commercially.

## Alternatives
SpacetimeDB (the database it is built on), cited by the README.

## For you
Ignore: a video game reference with no direct link to data or MLOps, with restrictive commercial-use clauses.
