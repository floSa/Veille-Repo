# berichan/ACNHMobileSpawner

> **Unity tool** for live-editing an Animal Crossing New Horizons game on Switch.

## The problem
Editing a save means stopping the game and going through a PC.

## What it actually does
Injects items, changes miles, bells, villagers and turnip prices.
Lets you place objects on the map, freeze values, create teleports and edit RAM in hexadecimal.
Communicates with the console via sys-botbase or USB-Botbase. Based on NHSE.

## How it is wired
```mermaid
flowchart TD
  SLN["ACNHMS_Source.slnx"] --> PS["ProjectSettings"]
  SLN --> PK["Packages/manifest.json"]
  UP["UnityUSBPlugin"] --> SLN
  RD["README.md"] --> SLN
  LIC["LICENSE"] --> RD
```

## Trying it
No command in the README. Compiled builds are provided for Windows, Android, macOS and iOS.

## Cost and gotchas
Requires a Switch with custom firmware, at the risk of a ban and loss of warranty. Use at your own risk.

## What it is not
Does not work on an unmodified console. Internal items can spoil other players' games online. The iOS versions are untested.

## Alternatives
- NHSE: the save editor the project draws from.

## For you
Skip: video game cheating on a modded console, unrelated to your job.
