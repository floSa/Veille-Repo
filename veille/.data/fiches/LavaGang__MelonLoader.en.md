# LavaGang/MelonLoader

> **Mod loader for Unity games**, on Mono and IL2CPP, for players and mod creators.

## The problem
Unity games make no provision for loading third-party code.

## What it actually does
A proxy DLL (`version.dll`) loads the loader when the game starts on Windows.
It loads the `Plugins` and `Mods` folders and writes logs.
Configuration is in `UserData/Loader.cfg`.
Linux is supported via Wine, Proton or natively; Android is in progress.

## How it is wired
Simplified diagram based on the one provided.
```mermaid
flowchart TD
  EXE["Game EXE"] --> PRX["version.dll"]
  PRX --> BOOT["Native Bootstrap"]
  BOOT --> MONO["MonoHandler"]
  BOOT --> IL2["Il2CppHandler"]
  MONO --> CORE["MelonLoader Core.cs"]
  IL2 --> CORE
  CORE --> MODS["Plugins et Mods"]
```

## Trying it
No command: download the archive from Releases and extract it into the game folder.

## Cost and gotchas
Free, Apache-2.0. IL2CPP games require the .NET 6.0 runtime.
Mods execute arbitrary code; check the game's terms of use.

## What it is not
Not affiliated with Unity. Provides no mods.

## Alternatives
No alternative named in the README.

## For you
Skip: video game modding, outside your scope.
