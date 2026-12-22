# coop-deluxe/sm64coopdx

> **Online multiplayer for the PC port** of Super Mario 64, moddable in Lua.

## The problem
Earlier multiplayer mods did not synchronise enemies and events: players did not truly share the same world.

## What it actually does
Synchronises entities and levels between players. Runs Lua mods, with a documented, automatically generated API. Continues the sm64ex-coop project.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> PC["src/pc"]
  PC --> G["src/game"]
  G --> E["src/engine"]
  PC --> MODS["mods/"]
  AUTO["autogen/"] --> DOCS["docs/lua"]
  AUTO --> MODS
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. It has to be compiled from source, going by the architecture. No licence declared, and the original game belongs to its publisher: legal risk on redistribution.

## What it is not
Not an official game or a free software project. The README documents neither installation nor the required game files.

## Alternatives
- sm64ex-coop: djoslin0's original project, which this one extends.

## For you
Skip: a game mod of uncertain legal status, with no use in data or MLOps.
