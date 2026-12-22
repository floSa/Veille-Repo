# GregTech-Odyssey/GregTech-Odyssey

> Tech and magic **Minecraft modpack** built on GregTech Modern, for long-progression players.

## The problem
Assembling tech and magic mods into a coherent, smooth progression is long and fragile.

## What it actually does
Provides a client pack that can be imported into CurseForge or other launchers, and a server package.
Adds machines, magic mods and GTOCore (progression, recipe parallelism, multithreading), guided by quests.

## How it is wired
```mermaid
flowchart TD
  P(("Player")) --> C["Client pack"]
  P --> L["Minecraft launcher"]
  G["GregTech Modern"] --> K["GTOCore features"]
  P --> Q["Quest progression"]
  Q --> QC["Quest chapters"]
  GC["gtceu.yaml"] --> G
```

## Trying it
No documented command: download the zip from Releases and import it into the launcher.

## Cost and gotchas
Free, but you need Minecraft, and a pack this large requires memory (need not quantified). The « Pre-release » releases are development versions.

## What it is not
Not reusable application code: mostly configuration and assets.
Third-party content keeps its own licences, some « All Rights Reserved » with permission.

## Alternatives
- None cited in the README as a replacement.

## For you
Skip: it is a game, with no technical building block transferable to an AI or MLOps project.
