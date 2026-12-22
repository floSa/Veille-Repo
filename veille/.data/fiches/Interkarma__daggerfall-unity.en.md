# Interkarma/daggerfall-unity

> An open source recreation of the game Daggerfall in the Unity engine, for players and modders.

## The problem
The original DOS game requires emulation and has aged badly.
It is hard to modify.

## What it actually does
Replays Daggerfall natively on Windows, Linux and macOS, with fixes and quality-of-life improvements.
Offers a retro mode, widescreen and extensive mod support.
The architecture provided only describes the bundled image post-processing package, not the game logic.

## How it is wired
```mermaid
flowchart TD
  MAN["Packages/manifest.json"] --> LAY["PostProcessLayer.cs"]
  VOL["PostProcessVolume.cs"] --> PRO["PostProcessProfile.cs"]
  PRO --> EFF["Effects"]
  LAY --> EFF
  EFF --> UBER["Uber.shader"]
```

## Trying it
No documented commands: unzip the release and point it to the DOS game.

## Cost and gotchas
Free, but a copy of DOS Daggerfall is needed for the assets (available for free on Steam).
Mods may raise the system requirements or make the game unstable.

## What it is not
It is not a complete standalone game: without the original files, nothing runs.
The mods presented are hosted separately, on Nexus.

## Alternatives
No alternative named in the README.

## For you
Skip it: a game project, with no component useful for data, AI or MLOps work.
