# bvschaik/julius

> Free reimplementation of Caesar III, to play it on current platforms.

## The problem
The original game runs poorly or not at all on recent systems.

## What it actually does
Reproduces the game logic, bugs included, with compatible saves.
Adds widescreen, windowed mode and comfort features.
Runs on Windows, Linux, macOS, Vita, Switch, Android and the browser.

## How it is wired
```mermaid
flowchart TD
  WIN["src/window"] --> CITY["src/city"]
  WID["src/widget"] --> MAP["src/map"]
  CITY --> BLD["src/building"]
  CITY --> MAP
  CM["CMakeLists.txt"] --> EXT["ext"]
  TST["test"] --> CITY
```

## Trying it
No command documented in the README: download the version for your platform.

## Cost and gotchas
The software is free, but the Caesar III files must be bought (GOG, Steam or CD), patched to 1.0.1.0.
The data folder must be writable.

## What it is not
Not a standalone game and no gameplay changes.
The original bugs are deliberately preserved.

## Alternatives
Augustus, a fork that adds gameplay changes, at the cost of saves that are not backward compatible.

## For you
Skip: a game project, unrelated to data or AI.
