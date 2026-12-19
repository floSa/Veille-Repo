# Facepunch/sbox-mounts

> The s&box "mounts": load the content of owned Steam games (maps, models, sounds) into s&box.

## The problem
The content of Steam games you already own cannot be used as is in s&box.

## What it actually does
Each mount converts, at runtime, the maps, models, materials, sounds and animations of an installed Steam game into s&box resources. The README lists, by engine (Source 1 and 2, GoldSrc, Unity, id Tech, etc.), what is supported: complete, partial or unknown.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart LR
  A[Jeu Steam installé] --> B[Mount par moteur .sbproj]
  B --> C[Conversion à l'exécution]
  C --> D[Ressources s&box]
  D --> E[Mode Sandbox et jeux workshop]
```

## Trying it
```bash
BuildMounts.bat
```
This command builds and copies the mounts into `game/mounts/` of the s&box installation.

## Cost and gotchas
You need s&box (Steam, staging branch) and must own the games concerned. `BuildMounts.bat` is a Windows script. No license declared: reuse rights for the code need clarifying.

## What it is not
It is not a standalone tool: it only makes sense inside s&box. It does not provide the games' content, only the conversion. Coverage varies a lot from game to game.

## Alternatives
No alternative named in the README.

## For you
Ignore: specific to video games and s&box, no data, AI or MLOps use, and no declared license.
