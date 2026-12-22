# tModLoader/tModLoader

> **Mod loader for Terraria** with an API, for players, mod creators and contributors.

## The problem
Without it, modifying Terraria means altering the game yourself, with no common API between mods.

## What it actually does
According to the architecture, it applies patches to the game, exposes hooks and a mod API, with an example mod, build tools and a porting tool. The README points to Steam and Discord.

## How it is wired
Simplified diagram based on the diagram.
```mermaid
flowchart TD
  setup["Setup (CLI/GUI)"] --> ex["ExampleMod"]
  build["tModBuildTasks"] --> ex
  ex --> core["Core Engine"]
  targets["tModLoader.targets"] --> core
  core --> game["Terraria"]
  test["Test Projects"] --> core
```

## Trying it
No command documented in the README; installation goes through Steam.

## Cost and gotchas
Free, but you must own Terraria. Support goes through Discord, with account creation.

## What it is not
Not a standalone game or a general-purpose engine. The README details neither the API nor the build.

## Alternatives
None named in the README.

## For you
Skip: this is game modding, with nothing for data or AI.
