# jynew/jynew

> **Unity framework for wuxia RPGs paying homage to a classic, for creating mods.**

## The problem
Recreating a tactical RPG and making it moddable requires maps, combat, scripts and editors.
A modder does not want to rebuild everything.

## What it actually does
Reconstructs the flow of Heroes of Jin Yong with turn-based combat.
Scenarios in Lua or visual graph, data in ScriptableObject, assets in AssetBundle.
Offers a mod launcher, sample mods and the Workshop; project declared finished.

## How it is wired
```mermaid
flowchart TD
  PK["jyx2/Packages/manifest.json"] --> PS["jyx2/ProjectSettings"]
  TAP["jyx2/TapSdkFiles"] --> PS
  IFIX["jyx2/IFixToolKit"] --> PS
  TL["jyx2/Tools"] --> PS
  LIC["COMMUNITY_LICENSE_FOR_JYX2"] --> ROOT["LICENSE"]
```

## Trying it
No command documented in the README; it refers to the developer manual and the downloads.

## Cost and gotchas
Commercial use forbidden and assets unusable outside the project, despite the MIT mention.
Odin, GPU Instancer, Rewired and some Asset Store effects have to be bought yourself.

## What it is not
Not a freely reusable template.
The project is complete: don't expect new features.

## Alternatives
- kyscpp: cited reference project, worth consulting for another implementation.

## For you
Skip: a game with heavy licence constraints, nothing for data or MLOps.
