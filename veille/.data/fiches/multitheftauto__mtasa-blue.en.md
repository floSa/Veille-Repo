# multitheftauto/mtasa-blue

> **Modification** adding network play to GTA San Andreas, for players and server creators.

## The problem
GTA San Andreas is a single-player game with no network mode or scriptable servers.

## What it actually does
Injects code into the game without modifying its files, adds networking and interface. A separate server runs game modes in Lua, grouped into "resources" downloaded automatically by clients, for hundreds of players.

## How it is wired
```mermaid
flowchart TD
  CC["Client/core"] --> CG["Client/game_sa"]
  CC --> CM["Client/mods"]
  SL["Server/launcher"] --> SC["Server/core"]
  SC --> SM["Server/mods"]
  CM --> SS["Shared/sdk"]
  SM --> SS
  PM["premake5.lua"] --> CC
```

## Trying it
```bash
docker pull ghcr.io/multitheftauto/mtasa-blue-build:latest
docker run --rm -v `pwd`:/build ghcr.io/multitheftauto/mtasa-blue-build:latest --arch=x64
```

## Cost and gotchas
Requires the original game. On Windows, compilation with Visual Studio 2026 and the DirectX SDK; ARM server builds are experimental.

## What it is not
Not a standalone game nor a Rockstar product. On Linux, only the server compiles.

## Alternatives
not documented

## For you
Ignore for data and AI: interesting only as a C++ case study of injection and network engine.
