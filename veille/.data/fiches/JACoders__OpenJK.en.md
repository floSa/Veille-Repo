# JACoders/OpenJK

> A community engine maintaining Jedi Academy and Jedi Outcast, compatible with mods.

## The problem
The original engines are unstable and limited to old platforms.

## What it actually does
Fixes bugs, improves performance and adds x86_64, Arm, Apple Silicon.
Three codebases: multiplayer, Academy single player, Outcast.
Serves as a base for new mods, without changing the gameplay.

## How it is wired
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> CG["codemp/game"]
  CM --> SG["code/game"]
  CG --> SH["shared/"]
  SG --> SH
  J["codeJK2"] --> SH
  SH --> LIB["lib/"]
```

## Trying it
```bash
brew install sdl2
```

## Cost and gotchas
You must own Jedi Academy (Steam, Amazon, GOG). Extract the build into GameData/.

## What it is not
Not the game: the data is not provided. No major new features.

## Alternatives
None named in the README.

## For you
Skip it: a retro video game, out of scope.
