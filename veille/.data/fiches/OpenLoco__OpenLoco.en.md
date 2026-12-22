# OpenLoco/OpenLoco

> **Open source reimplementation** of the transport management game Locomotion, for nostalgic players.

## The problem
The original, written in x86 assembly, is hard to fix, extend and port.

## What it actually does
The game has been entirely rewritten in C++ (December 2025) and runs on Windows, Linux and macOS. The next goals are a solid multiplayer and larger map and vehicle limits, constrained by the old save format.

## How it is wired
```mermaid
flowchart TD
  A["CMakeLists.txt"] --> B["src/OpenLoco"]
  B --> C["src/Engine"]
  B --> D["src/Platform"]
  C --> E["src/Core"]
  D --> E
  F["data/language"] --> B
  G["vcpkg.json"] --> A
```

## Trying it
Binaries in the GitHub releases, or compile on Linux and macOS:
```bash
cmake --preset posix
cmake --build --preset posix-release
```

## Cost and gotchas
The original game files are mandatory (buy on Steam or GOG). The macOS builds are not signed and Gatekeeper may block them.

## What it is not
Not a standalone game, nor free in its assets. Multiplayer is a goal, not an existing feature.

## Alternatives
No direct alternative: OpenTTD and OpenRCT2, cited, concern other games.

## For you
Skip: a C++ hobby project, unrelated to data or AI.
