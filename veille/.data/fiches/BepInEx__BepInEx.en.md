# BepInEx/BepInEx

> **Plugin framework for modding Unity and .NET games, aimed at modders.**

## The problem
Modifying a built game forces you to patch its binaries by hand, with conflicts between mods.
Each game starts from scratch.

## What it actually does
Starts before the game, patches the assemblies, discovers plugins, resolves their dependencies and initializes them.
Offers shared configuration and logging.
Covers Unity Mono, IL2CPP and .NET (XNA, MonoGame); only Unity Mono has stable releases.

## How it is wired
```mermaid
flowchart TD
  DOOR["Unity Doorstop"] --> PRE["UnityPreloader.cs"]
  PRE --> PATCH["AssemblyPatcher.cs"]
  PRE --> CHAIN["BaseChainloader.cs"]
  CHAIN --> PLUG["IPlugin.cs"]
  PLUG --> CFG["ConfigFile.cs"]
  PLUG --> LOG["Logger.cs"]
```

## Trying it
No command documented in the README; it refers to external installation guides.

## Cost and gotchas
IL2CPP is not supported on macOS or ARM.
Modding a game may violate its terms of use.

## What it is not
Neither a mod nor a mod manager.
BepInEx 6 is only available as "bleeding edge" builds.

## Alternatives
None presented as a competitor: MelonLoader, IPA or uMod appear as compatible plugin loaders.

## For you
Skip it for data and MLOps; worth remembering only for plugging an AI agent into a Unity game.
