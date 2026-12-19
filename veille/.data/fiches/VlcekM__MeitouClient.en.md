# VlcekM/MeitouClient

> C#/.NET 11 reimplementation of the game Kenshi, which loads the original content, mods and saves.

## The problem
Kenshi's original engine is frozen; replaying and modding the game on other platforms is limited.

## What it actually does
A game engine rewritten in C#. It requires a legal installed copy of Kenshi: no asset is shipped. It aims for compatibility with Forgotten Construction Set mods and offers a C# modding API. A dedicated launcher installs and updates the game, on Windows, Linux and macOS.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart TD
  A["Meitou Launcher"] --> B["MeitouClient"]
  C["Copie légale de Kenshi"] --> B
  D["Mods FCS"] --> B
  B --> E["src/Meitou.Game"]
```

## Trying it
```bash
dotnet build -c Release
dotnet test -c Release --filter "Category!=Slow&Category!=Bench"
dotnet run -c Release --project src/Meitou.Game
```

## Cost and gotchas
Free, but you must own Kenshi. Build: .NET 11 SDK required (not in the list of prerequisites). Slow tests: assets, GPU, quiet machine.

## What it is not
Not a standalone game: without the original game, nothing starts. Young project (created in October 2026), unstable interfaces.

## Alternatives
No alternative named.

## For you
Ignore: a C# game unrelated to data or AI, and still experimental.
