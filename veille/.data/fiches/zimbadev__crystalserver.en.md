# zimbadev/crystalserver

> **A Tibia-like MMORPG server emulator** in C++, for hosting your own game server.

## The problem
Hosting a Tibia server requires a stable distribution and its content.

## What it actually does
A fork of The Forgotten Server: the engine handles creatures, items and the game loop.
A Lua API loads the content of the `data`, `data-global` and `data-crystal` folders.
Persistence goes through an SQL schema; guided scripts automate the build.

## How it is wired
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> ENT["src/crystalserver.cpp"]
  ENT --> GAME["src/game"]
  GAME --> CRE["src/creatures"]
  GAME --> LUA["src/lua"]
  LUA --> DATA["data core.lua"]
  GAME --> IO["src/io"]
  IO --> SQL["schema.sql"]
```

## Trying it
```bash
chmod +x linux_installer.sh
./linux_installer.sh
```

## Cost and gotchas
Free, GPL-2.0. C++ build and a database required; do not run the script with `sudo`. A separate game client is needed.

## What it is not
It is not the official game or a client.
The map editor is a separate tool.

## Alternatives
No alternative named in the README.

## For you
Skip: a game server, outside any data or MLOps need.
