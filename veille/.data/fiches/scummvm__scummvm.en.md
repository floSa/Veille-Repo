# scummvm/scummvm

> **Interpreter for replaying classic adventure and role-playing games on current devices.**

## The problem
The executables of old games no longer run on recent systems.
The game data, however, remains usable.

## What it actually does
It replaces the original executable with an engine specific to each game.
The engines share a graphics, audio and image core.
A backend layer adapts everything to each system, with a graphical launcher.

## How it is wired
```mermaid
flowchart TD
  cfg["configure"] --> eng["engines/"]
  eng --> com["common/"]
  eng --> gfx["graphics/"]
  eng --> aud["audio/"]
  gfx --> bk["backends/"]
  aud --> bk
  bk --> plt["backends/platform/"]
```

## Trying it
No command documented: download ScummVM, then "Add game" on the data folder.

## Cost and gotchas
Free, under GPL-3.0; game data is not provided.
Only games listed as compatible are guaranteed playable.

## What it is not
It is not a machine emulator.
It is not a game store.

## Alternatives
No alternative named in the README.

## For you
Skip for work: excellent leisure software, with no use in data / AI.
