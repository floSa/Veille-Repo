# luanti-org/luanti

> **Free voxel game engine, extensible in Lua, for players and game creators.**

## The problem
Creating a block game or a moddable server without depending on a proprietary game.

## What it actually does
C++ engine (formerly Minetest) with client, dedicated server and single player. Games and mods are written in Lua. The server is authoritative, generates the world and persists it (files, SQLite3, LevelDB, PostgreSQL, Redis). Rendering through a base derived from Irrlicht.

## How it is wired
```mermaid
flowchart TD
  M["main.cpp"] --> CL["clientlauncher.cpp"]
  M --> S["server.cpp"]
  CL --> G["game.cpp"]
  S --> E["emerge.cpp"]
  S --> DB["database.cpp"]
  S --> LUA["scripting_server.cpp"]
  S --> NET["networkprotocol.cpp"]
```

## Trying it
No documented command in the README, which points to the build and Docker guides.

## Cost and gotchas
Free. The licence is not identified by GitHub: check it before reuse.

## What it is not
Not a single complete game: it is an engine, content comes from games and mods. Not a documented reinforcement learning environment.

## Alternatives
None named in the README.

## For you
Unrelated to data or MLOps work, except as a playground for Lua scripting.
