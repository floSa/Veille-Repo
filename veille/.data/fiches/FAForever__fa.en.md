# FAForever/fa

> **Community patch** for Supreme Commander Forged Alliance, for players of this game.

## The problem
The original game is no longer maintained by its publisher for the use the community wants to make of it.
An up-to-date client, maps, mods and matchmaking are missing.

## What it actually does
Contains the Lua code and assets of the patch: simulation, interface, AI and unit blueprints.
The init files load the session hooks, which start the simulation and the interface.
The community provides alongside it a client, a backend and a website.

## How it is wired
```mermaid
flowchart TD
  A["init.lua et init_shared.lua"] --> B["schook/lua SessionInit et SimSync"]
  B --> C["lua/sim"]
  B --> D["lua/ui"]
  C --> E["lua/AI et lua/aibrains"]
  C --> F["units blueprints"]
  F --> G["projectiles"]
```

## Trying it
No documented command: you register on the website, prove ownership of the game via Steam or GOG, then install the client.

## Cost and gotchas
You have to buy Supreme Commander: Forged Alliance and create an account.
No declared license: reusing the code is not allowed by default.

## What it is not
It is neither a standalone game nor a free engine: the engine remains that of the commercial game.
The co-op campaign lives in separate repositories.

## Alternatives
None named in the README.

## For you
Outside the data and AI field; at a stretch a reading ground for game AI in Lua, but without a clear license, so skip.
