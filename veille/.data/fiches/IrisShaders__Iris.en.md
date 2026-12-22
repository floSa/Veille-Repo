# IrisShaders/Iris

> A shader mod for Minecraft, compatible with OptiFine packs, for players.

## The problem
OptiFine has a restrictive license and coexists poorly with other mods, including Sodium. ShadersMod has not been updated since version 1.12.

## What it actually does
It loads existing shader packs on recent versions of the game, with Sodium for performance. The logic is shared, with adapters for Fabric and NeoForge. New features are planned for shader authors. Some packs are not supported.

## How it is wired
```mermaid
flowchart TD
  ST["settings.gradle.kts"] --> BG["build.gradle.kts"]
  BG --> CS["common/src"]
  FB["fabric/src"] --> CS
  NF["neoforge/src"] --> CS
  CS --> DH["DHApi.jar"]
```

## Trying it
No documented commands: the README points to the website for downloads and to the developer documentation.

## Cost and gotchas
Free, but you need Minecraft and a graphics card. The number of open issues is high.

## What it is not
It is not a shader pack. Parity with OptiFine remains incomplete.

## Alternatives
- Canvas: another shader mod, with its own pack format.

## For you
Skip it: a game mod, unrelated to data or machine learning.
