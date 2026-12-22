# FakeFishGames/Barotrauma

> **Source code of a submarine survival game**, for C# modders and contributors.

## The problem
Modding a game in depth is hard when its code cannot be consulted.

## What it actually does
Publishes the game's C# code: shared logic, client and dedicated server.
Bundles the rendering, Steam, audio, video and font libraries.
The Deploy and BuildScripts scripts are used to publish on Steam.

## How it is wired
```mermaid
flowchart TD
  SHARED["BarotraumaShared"] --> CLIENT["BarotraumaClient"]
  SHARED --> SERVER["BarotraumaServer"]
  TEST["BarotraumaTest"] --> SHARED
  CLIENT --> MONO["MonoGame.Framework"]
  CLIENT --> STEAM["Facepunch.Steamworks"]
  CLIENT --> OPUS["Concentus"]
```

## Trying it
No documented command: the README cites Visual Studio (Windows, macOS) or the .NET 8 SDK (Linux).

## Cost and gotchas
Needs C# 10 and .NET. The README asks you to read the EULA before downloading the sources: no free licence is declared.

## What it is not
Not an open source project in the usual sense: reuse rights depend on the EULA.
Not a game engine library reusable as is.

## Alternatives
No alternative named in the README.

## For you
Skip: a C# video game under a EULA, nothing for data, AI or MLOps work.
