# HarbourMasters/Ghostship

> **A port of Super Mario 64** to PC, mobile and consoles, from your own ROM.

## The problem
The original game only runs on its console, without modern options or mods.

## What it actually does
Builds on the decompiled code and converts a US or Japanese ROM into an asset archive. Several graphics backends, mods in `.o2r` format, and versions for Windows, Linux, macOS, Switch, Android and Xbox in developer mode.

## How it is wired
```mermaid
flowchart TD
  EX["extract_assets.py"] --> PT["src/port"]
  GM["src/game"] --> EN["src/engine"]
  GM --> AU["src/audio"]
  GM --> LV["levels"]
  GM --> PT
  PT --> SH["port/shaders"]
```

## Trying it
No documented commands: download a release, launch it and pick your `.z64` ROM.

## Cost and gotchas
You must supply a ROM, verified by SHA-1 hash. The displayed MIT license does not cover rights to the game.

## What it is not
Not an emulator, and no protected assets are distributed. The legal status of the decompilation is not addressed.

## Alternatives
None cited in the README.

## For you
Skip it: a retro-compatibility hobby unrelated to your job.
