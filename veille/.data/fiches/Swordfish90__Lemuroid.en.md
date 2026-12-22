# Swordfish90/Lemuroid

> **Libretro-based Android emulator**, designed to be easy to use for players on mobile and TV.

## The problem
Emulating old consoles on Android often requires configuring a lot of things.
Navigation and saving are poorly integrated.

## What it actually does
Scans and indexes ROMs, including zipped ones.
Automatically saves and restores state, with cloud sync.
Offers adjustable touch controls, gamepad, local multiplayer and LCD or CRT screen simulation.
Works on Android TV.

## How it is wired
```mermaid
flowchart TD
  EXT["lemuroid-app-ext-play"] --> APP["lemuroid-app"]
  FREE["lemuroid-app-ext-free"] --> APP
  APP --> TI["lemuroid-touchinput"]
  APP --> RS["retrograde-app-shared"]
  RS --> DB["schemas - base Room"]
  RS --> MD["lemuroid-metadata-libretro-db"]
```

## Trying it
No documented command. The application installs from F-Droid or Google Play.

## Cost and gotchas
Free. GPL-3.0 license: any modified redistribution must stay under GPL.
610 open issues.

## What it is not
Not a game provider: the README describes no included ROM.
Not a reusable emulation library as is.

## Alternatives
No alternative named in the README (it only says it derives from Retrograde).

## For you
Skip it: a leisure Android app, unrelated to data, AI or MLOps.
