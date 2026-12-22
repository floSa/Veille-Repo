# NEZNAMY/TAB

> Minecraft plugin for displaying information to players, for server administrators.

## The problem
The native display of the player list and names is not very customizable and varies across server platforms.

## What it actually does
It displays configurable information to players. The common logic is shared, with an adapter module for Bukkit, BungeeCord, Velocity, Fabric, Forge and NeoForge, all bundled into a single universal jar. The features are detailed in the wiki.

## How it is wired
```mermaid
flowchart TD
  API["api/src"] --> SH["shared/src"]
  SH --> BK["bukkit/src"]
  SH --> VL["velocity/src"]
  SH --> FB["fabric/src"]
  SH --> NF["neoforge/src"]
  BL["build-logic/src"] --> JAR["jar universel"]
  BK --> JAR
```

## Trying it
```bash
./gradlew build
```

## Cost and gotchas
Free, Apache-2.0. Building requires JDK 25 at minimum. The author no longer accepts feature requests and does not provide free support.

## What it is not
It is not a support service: issues are for bugs, not configuration help.

## Alternatives
None named in the README.

## For you
Skip it: a game plugin, unrelated to data or MLOps work.
