# MinecraftForge/MinecraftForge

> **Mod API and loader for Minecraft, aimed at players and mod creators.**

## The problem
Minecraft on its own does not offer a stable API to load mods and make them coexist.

## What it actually does
Applies patches to the game and compiles the modding API.
At launch, the loader discovers mods through language modules.
Provides a project template for creators and an installer for players.

## How it is wired
```mermaid
flowchart TD
  BL["build-logic"] --> PATCH["patches/minecraft"]
  PATCH --> SRC["src/main"]
  LOADER["fmlloader"] --> CORE["fmlcore"]
  CORE --> LANG["javafmllanguage"]
  LANG --> SRC
  BL --> MDK["forge-mdk"]
```

## Trying it
No command documented in the README: the installer is downloaded from the Forge site.

## Cost and gotchas
Free; license to be checked in the repository.
You need the Java version required by the Minecraft version (8 to 25).

## What it is not
Not a mod in itself nor the game: you need to own Minecraft.
"Latest" versions may be more unstable than "Recommended" ones.

## Alternatives
No alternative named in the README.

## For you
Skip it: game modding in Java, unrelated to data or AI.
