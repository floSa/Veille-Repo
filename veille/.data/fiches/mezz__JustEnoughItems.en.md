# mezz/JustEnoughItems

> Minecraft mod that displays items and recipes, with an API for modders.

## The problem
With many mods, finding out how to craft an item becomes impractical.

## What it actually does
It shows the list of items and their recipes and exposes an API that other mods use. The common logic is shared between the NeoForge, Fabric and Forge adaptations, across several game versions.

## How it is wired
```mermaid
flowchart TD
  LIB["Library/src"] --> COM["Common/src"]
  GUI["Gui/src"] --> COM
  COM --> NEO["NeoForge/src"]
  COM --> FAB["Fabric/src"]
  NEO --> JEN["Jenkinsfile"]
  FAB --> JEN
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free, MIT. You need Minecraft and the mod loader of the same version.

## What it is not
It is not a coremod nor a content mod: items and recipes only.

## Alternatives
None named in the README.

## For you
Ignore: a game mod, unrelated to data or MLOps work.
