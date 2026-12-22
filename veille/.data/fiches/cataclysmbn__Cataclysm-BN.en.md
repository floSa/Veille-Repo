# cataclysmbn/Cataclysm-BN

> **Post-apocalyptic survival roguelike**, a fork of Cataclysm: Dark Days Ahead.

## The problem
Players wanting a different direction from the original need a separate branch.

## What it actually does
Generated persistent world, survival, vehicles and monsters.
C++ engine, data in JSON, mods and Lua scripts.

## How it is wired
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> SRC["src/"]
  J["data/json"] --> SRC
  MODS["data/mods"] --> J
  SRC --> LUA["src/lua"]
  TST["tests/"] --> SRC
  AND["android/app"] --> SRC
```

## Trying it
No command documented in the README; download an executable or follow the build documentation.

## Cost and gotchas
Free. Back up the user data folders before updating; the tutorial may not work.

## What it is not
It is not Dark Days Ahead.
Third-party launchers are not supported.

## Alternatives
Cataclysm: Dark Days Ahead: the original project, with its own direction.

## For you
Skip, since it is a game with nothing for a data or AI profile.
