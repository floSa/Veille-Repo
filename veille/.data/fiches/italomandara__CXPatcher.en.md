# italomandara/CXPatcher

> **macOS patcher** that updates CrossOver's graphics components, for Mac gamers.

## The problem
CrossOver ships versions of DXVK, MoltenVK or D3DMetal that sometimes lag behind, which blocks games.

## What it actually does
It replaces DXVK, D3DMetal (GPTK) and MoltenVK in a copy of CrossOver, or updates DXMT.
It improves Unreal Engine 4 compatibility and lets you adjust colour profiles.
It creates a bottles folder prefixed CXP and offers a restore.

## How it is wired
```mermaid
flowchart TD
  A["Crossover_patcherApp.swift"] --> CV["ContentView.swift"]
  CV --> AS["AppSelector.swift"]
  CV --> TG["Toggles DXVK et MoltenVK"]
  TG --> O["Options.swift"]
  AS --> U["Utils.swift"]
  U --> RES["Resources/lib"]
  RES --> CX["lib/wine/dxvk"]
  O --> CF["CrossOver.conf"]
```

## Trying it
No command documented in the README: download from the Releases page or a dedicated Homebrew tap.

## Cost and gotchas
A CrossOver license is still required. The patch voids CodeWeavers support and can render the application unusable. Archived repository, announced successor: Procyon.

## What it is not
Not an official tool nor a license bypass. Games with anti-cheat or anti-tamper do not work.

## Alternatives
- Procyon: successor announced by the author.

## For you
Skip: archived repository, for gaming on Mac, unrelated to data or AI.
