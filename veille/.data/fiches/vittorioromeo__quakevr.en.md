# vittorioromeo/quakevr

> **A virtual reality mod** for Quake (1996), with physical interactions, for PCVR players.

## The problem
The original Quake has no gestures, body or interactions suited to a headset.

## What it actually does
Rebuilds Quake VR on the Ironwail engine with OpenXR.
Adds dual wielding, melee, throwing, swimming, climbing, ragdolls and relit maps.
An installer reads your copy of Quake without modifying it.
The QuakeC scripts are compiled with FTEQCC.

## How it is wired
```mermaid
flowchart TD
  Q["Quake/"] --> VR["Quake/vr (OpenXR)"]
  Q --> TP["Quake/thirdparty"]
  FT["Tools/fteqcc"] --> QC["QC/ad"]
  QC --> QV["quakevr/"]
  IN["Installer/src"] --> RL["Misc/release"]
  RL --> WN["Windows/OpenXR et SDL2"]
```

## Trying it
```bash
msbuild Windows\VisualStudio\ironwail.sln -p:Configuration=Release -p:Platform=x64 -p:QvrQcCompiler= -m
dotnet build Installer\QuakeVR.Installer.sln
```

## Cost and gotchas
Full Quake to buy, Windows x64 PC with OpenGL 4.3 and a PCVR headset.
Tested only on Meta Quest 3 via Virtual Desktop; multiplayer in progress.

## What it is not
Not a standalone headset game.
Saves from the old Quake VR are not carried over.

## Alternatives
- quakevr-old: earlier version on QuakeSpasm-Spiked and OpenVR.

## For you
Skip: a virtual reality game, unrelated to data or AI work.
