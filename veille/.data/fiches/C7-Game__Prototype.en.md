# C7-Game/Prototype

> **Free reimagining** of Civilization III on Godot, for players and modders.

## The problem
Civilization III imposes arbitrary limits and has broken features.
Modding it and running it on recent platforms remains difficult.

## What it actually does
OpenCiv3 is a 4X game written in C# on Godot, with a separate rules engine and behaviors in Lua.
It reads Civ3 BIQ and SAV files and converts its images.
It is playable in a rudimentary way, with missing mechanics and late-game content.

## How it is wired
```mermaid
flowchart TD
  C7["C7"] --> ENG["C7Engine"]
  ENG --> GD["C7GameData"]
  ENG --> AI["C7Engine/AI"]
  ENG --> Q3["QueryCiv3"]
  Q3 --> BLA["Blast"]
  C7 --> CVM["ConvertCiv3Media"]
  TST["EngineTests"] --> ENG
```

## Trying it
No documented command: download the stable version from the releases page.

## Cost and gotchas
64-bit Windows, Linux or macOS, about 200 to 300 MB.
A copy of Civilization III Complete is recommended; without it, placeholder graphics.

## What it is not
It is not a finished game: it is in pre-alpha.
It is neither affiliated with nor endorsed by Firaxis or Take-Two.

## Alternatives
No alternative named in the README.

## For you
Skip it: a pre-alpha game project, unrelated to data or MLOps.
