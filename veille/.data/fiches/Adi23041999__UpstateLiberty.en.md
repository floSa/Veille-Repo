# Adi23041999/UpstateLiberty

> **Map mod adding a large region to GTA III, for PC players.**

## The problem
The original map is limited.
Adding a region also requires raising the engine's limits.

## What it actually does
Adds Upstate with maps, textures and scripts, loaded through ASI and CLEO plugins.
The authoring sources are in `_dev`.
A free-roam mode with teleportation is documented.

## How it is wired
```mermaid
flowchart TD
  MAX["_dev/3dsmax"] --> MAPS["data/maps"]
  SRC["_dev/script"] --> SCM["data/main.scm"]
  TEX["_dev/texturesource"] --> TXD["models/txd.img"]
  ASI["III.Upstate.asi"] --> DAT["data/gta3.dat"]
  DAT --> MAPS
  LIM["LimitAdjuster.ini"] --> ASI
```

## Trying it
No shell command: install Ultimate ASI Loader then copy the files into the game, or use modloader.

## Cost and gotchas
You need GTA III, executable 1.0 only. Saves are not compatible.

## What it is not
It is not a standalone game.
Old versions of SilentPatch or gtadebug cause crashes.

## Alternatives
None cited in the README.

## For you
Skip: a game mod, unrelated to your field.
