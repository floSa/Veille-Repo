# KyleBeep/Legacy-Connector

> **NeoForge 1.21.1 mod** that loads old Forge mods without modifying them, for Minecraft players.

## The problem
Many mods exist only for old Minecraft versions and have never been ported.
Without translation at load time, they remain unusable alongside modern mods.

## What it actually does
Translates each old jar at launch and runs it as a NeoForge mod, without touching the original.
Provides the APIs of the time: blocks, items, world generation, packets, rendering.
Replaces obsolete libraries with modern equivalents (Curios, JEI, Jade).
Caches the translations and writes a report per jar in the logs.

## How it is wired
```mermaid
flowchart TD
  gb["build.gradle"] --> load["loader/src - chargement"]
  load --> main["src/main - traduction des API"]
  test["src/test"] --> main
  mods["testmods"] --> load
  compat["tools/compat"] --> data["docs/data"]
  ex["examples - mods API"] --> main
```

## Trying it
```bash
./gradlew bundleJar
./gradlew build
```

## Cost and gotchas
Requires NeoForge 21.1.x, Java 21, TerraBlender; JDK 21 to compile.
Maturity varies with the targeted version: back up your worlds. Some coremods require the original client jar.

## What it is not
Not a Fabric or Forge mod: NeoForge 1.21.1 only. Not a guarantee that every mod works.
The author states that Claude Code writes most of the code, tests and documentation.

## Alternatives
- Retromod: also covers Fabric and Quilt, for lightly intrusive mods.
- Retrofit (Astryxx): makes 1.7.10 and 1.20.1 mods cooperate without porting them to a modern game.
- Sinytra Connector: for running Fabric mods on NeoForge.

## For you
Skip for work, it is video games; only the example of a large project written with an agent is worth a look.
