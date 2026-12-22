# space-wizards/RobustToolbox

> Multiplayer **game engine** designed for Space Station 14, for its contributors.

## The problem
A multiplayer simulation game like SS14 needs a suitable engine.
The engine alone does not start: it needs the content repo.

## What it actually does
The common code `Robust.Shared` handles entities, physics, networking and serialisation.
The server streams the game state to the client, which handles rendering and interface.
Analysers, packaging, benchmarks and integration tests complete the set.

## How it is wired
```mermaid
flowchart TD
  CL["Robust.Client"] --> SH["Robust.Shared"]
  SV["Robust.Server"] --> SH
  SH --> NET["Shared/Network"]
  SH --> SER["Shared/Serialization"]
  UT["Robust.UnitTesting"] --> SH
  BEN["Robust.Benchmarks"] --> SH
```

## Trying it
No documented command: the README points to the content repo for development.

## Cost and gotchas
Free; the licence is to be read in `legal.md`.
The authors aim for use outside SS14, without that being achieved yet. More than 900 open tickets.

## What it is not
It is not a ready-to-use general-purpose engine.
It is not a game: you need the content as well.

## Alternatives
No alternative named in the README.

## For you
Skip: a specialised game engine, with nothing for data or MLOps.
