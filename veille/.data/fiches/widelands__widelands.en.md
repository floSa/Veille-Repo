# widelands/widelands

> A free real-time strategy game inspired by Settlers II, for players.

## The problem
There was no building and strategy game in that spirit that was free and playable over a network.

## What it actually does
It offers single-player campaigns and a multiplayer mode.
The C++ engine loads tribes, maps and campaigns described by Lua scripts.
It compiles on Linux, Windows and macOS.

## How it is wired
```mermaid
flowchart TD
  cm["CMakeLists.txt"] --> logic["src/logic"]
  ui["src/ui"] --> gfx["src/graphic"]
  logic --> lua["src/scripting"]
  lua --> tribes["data/tribes"]
  lua --> camp["data/campaigns"]
```

## Trying it
```bash
./install-dependencies.sh
./compile.sh -r -w
./widelands
```

## Cost and gotchas
Free; compiling requires SDL2, Asio, GLEW and other libraries.

## What it is not
Not a generic engine.
The project rejects contributions produced by AI.

## Alternatives
None named in the README, apart from the original game that inspires it.

## For you
Skip: a game, and it rejects AI-generated code.
