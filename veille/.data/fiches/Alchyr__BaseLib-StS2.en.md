# Alchyr/BaseLib-StS2

> A **base mod** for Slay the Spire 2, which other mods depend on.

## The problem
Every mod adding cards or characters would have to rewrite the same game patches.

## What it actually does
Registers Harmony patches and provides base classes for cards, relics and characters, with hooks, localisation and configuration.

## How it is wired
```mermaid
flowchart TD
  BM["BaseLibMain.cs"] --> CFG["ModConfigRegistry.cs"]
  BM --> PC["Patches/Content"]
  BM --> PL["Patches/Localization"]
  PC --> AB["Abstracts"]
  PC --> HK["Hooks"]
```

## Trying it
No command documented: copy `.dll`, `.pck` and `.json` into `Slay the Spire 2/mods`.

## Cost and gotchas
Free; you need the game. Paths to adjust at the top of the csproj to compile.

## What it is not
Not a content mod on its own.

## Alternatives
- ModTemplate-StS2: template cited to start a mod, complementary rather than a replacement.

## For you
Skip it: game modding, with no professional interest.
