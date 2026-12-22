# PaperMC/Folia

> **Fork of the Paper Minecraft server** that splits the world into regions processed in parallel.

## The problem
A Minecraft server runs its loop on a single main thread, which saturates when there are many players.

## What it actually does
Groups nearby loaded chunks into independent regions, each with its own 20 TPS loop, on a thread pool.
The repository mostly contains `.patch` files, applied to Paper then compiled with Gradle.
Provides per-region and per-entity schedulers for plugins.

## How it is wired
```mermaid
flowchart TD
  T1["patch.sh"] --> P1["folia-api/paper-patches"]
  T1 --> P2["folia-server/minecraft-patches"]
  T1 --> P3["folia-server/paper-patches"]
  T3["REGION_LOGIC.md"] --> P2
  P2 --> B1["build.gradle.kts"]
  B2["settings.gradle.kts"] --> B1
```

## Trying it
No command documented in the README; it points to the papermc.io downloads.

## Cost and gotchas
Recommended hardware: at least 16 physical cores. Thread allocation is tuned by hand. Java required.
Plugins must be declared `folia-supported: true`; expect zero compatibility with existing ones.

## What it is not
Not a replacement for Paper: several APIs are broken (scoreboard, world loading, `teleport`).
Mostly useful for spread-out players, not for a small server.

## Alternatives
Paper: to be preferred if you depend on existing plugins.

## For you
Outside your job; only the design of region-based parallelism deserves a read out of curiosity.
