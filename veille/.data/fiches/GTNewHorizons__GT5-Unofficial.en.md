# GTNewHorizons/GT5-Unofficial

> **GregTech 5 Minecraft mod modified for the GT New Horizons pack.**

## The problem
The original GT5 is no longer maintained and lacks endgame content for this pack.

## What it actually does
Decompiled and heavily modified version of GT5.07.07, which extends the endgame.
Includes mixins, tests and a duration format for the jukebox.

## How it is wired
```mermaid
flowchart TD
  B["build.gradle.kts"] --> D["dependencies.gradle"]
  B --> M["src/main - mod"]
  X["src/mixin"] --> M
  T["src/test"] --> M
  F["src/functionalTest"] --> M
```

## Trying it
```bash
git clone --depth 3 https://github.com/GTNewHorizons/GT5-Unofficial.git GT5-Unofficial
./gradlew build
```

## Cost and gotchas
Free (LGPL-3.0). Requires Java and Minecraft Forge; IndustrialCraft2 experimental mandatory.
Some Forge versions (1428-1480) break multiplayer; 1614 is recommended.

## What it is not
Not a generic standalone mod: it is designed for the GTNH pack.
Bugs are reported on the main GTNH repository.

## Alternatives
None named in the README.

## For you
Skip: game modding, unrelated to your work.
