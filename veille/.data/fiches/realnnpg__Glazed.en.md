# realnnpg/Glazed

> **Cheat addon** for Meteor Client, aimed at players of the DonutSMP Minecraft server.

## The problem
Players want to automate the server's repetitive tasks and locate bases and players.

## What it actually does
Adds 66 modules: automatic sales and orders, visual detection of blocks and entities, combat macros.
Integrates ExploitPreventer, an anti-exploit mod.
Compiles with Gradle and local jars.

## How it is wired
```mermaid
flowchart TD
  A["build.gradle.kts"] --> E["src/main modules"]
  H["libs/exploitpreventer jar"] --> E
  J["libs/opensesame-core jar"] --> E
  E --> F["meteor-addon-list.json"]
```

## Trying it
No command documented: drop Meteor Client, Baritone, Fabric API and the addon into `.minecraft/mods`.

## Cost and gotchas
Risk of ban and item loss, acknowledged by the README, which advises a secondary account.
Prebuilt jars are included.

## What it is not
Not a neutral mod: it is an unfair advantage in multiplayer.
Of little use outside DonutSMP.

## Alternatives
- Meteor Client: the base client, with its built-in modules.

## For you
Skip: game cheating, with no professional interest and a risk of sanction.
