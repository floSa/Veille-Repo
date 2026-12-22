# SuperTux/supertux

> Free platform game inspired by Super Mario, for players and contributors.

## The problem
There was no classic platformer that was free and available on common systems.

## What it actually does
Tux crosses several worlds, jumps on enemies and collects power-ups to save Penny.
The game is played with keyboard or controller, with remappable controls.
The C++ engine loads levels, sounds and translations from `data`.

## How it is wired
```mermaid
flowchart TD
  main["src/main.cpp"] --> st["src/supertux"]
  st --> obj["src/object"]
  obj --> bad["src/badguy"]
  st --> vid["src/video"]
  lev["data/levels"] --> st
  cm["CMakeLists.txt"] --> main
```

## Trying it
No command documented in the README: download a stable release or read `INSTALL.md`.

## Cost and gotchas
Free; on macOS the application is unsigned and is opened through the context menu.

## What it is not
Not a generic game engine.
Most data is under CC-BY-SA, to be distinguished from the GPL code.

## Alternatives
No alternative repository named in the README.

## For you
Skip it: it is a game, with no building block useful for data or MLOps work.
