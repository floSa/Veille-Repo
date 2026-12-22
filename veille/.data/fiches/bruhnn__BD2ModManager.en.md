# bruhnn/BD2ModManager

> **Desktop mod manager for the game Brown Dust 2.**

## The problem
Enabling, disabling and copying mods by hand into the game folder is tedious and error-prone.

## What it actually does
Manages a separate mods folder, with individual activation and preview. Synchronization writes the active mods into a `BD2MM` folder of BrownDustX. Two methods: copy, without admin rights but slow, or symbolic link, fast but admin required.

## How it is wired
```mermaid
flowchart TD
  APP["src/App.vue"] --> PG["src/pages"]
  PG --> ST["src/stores"]
  ST --> CO["src/composables"]
  CO --> LIB["src-tauri/src/lib.rs"]
  LIB --> DA["src-tauri/data/characters.json"]
  LIB --> BI["src-tauri/binaries BD2Sconverter"]
```

## Trying it
No command documented. Download the latest version, choose the game folder, install BepInEx and BrownDustX, then synchronize.

## Cost and gotchas
BepInEx and BrownDustX are obtained from their Discord. Before uninstalling the game, unsynchronize in symbolic link mode, otherwise the uninstaller may delete your mods.

## What it is not
Does not provide the mods and does not install BrownDustX for you. Any change is applied only after synchronization. Tied to a single game.

## Alternatives
None cited in the README.

## For you
Skip: a modding tool for a specific game, unrelated to your job.
