# Noamm9/NoammAddons

> **Fabric mod for Minecraft SkyBlock, ported to version 26.3.**

## The problem
SkyBlock players want helpers the game does not offer.
The README does not say which ones.

## What it actually does
Kotlin mod configurable through the `/na` command.
Stonecutter compiles the same code for several Minecraft versions.

## How it is wired
```mermaid
flowchart TD
  B["build.gradle.kts"] --> S["stonecutter.gradle.kts"]
  S --> V2["versions/26.2"]
  S --> V3["versions/26.3"]
  V3 --> M["src/main"]
  M --> T["src/test"]
```

## Trying it
No documented commands: drop the `.jar` files into `.minecraft/mods`, then launch the Fabric profile.

## Cost and gotchas
Free (CC0-1.0). Needs Java, Fabric, Fabric API and Fabric Kotlin Language.

## What it is not
Not a development tool.
The features are not documented, nor is their compliance with server rules.

## Alternatives
None named in the README.

## For you
Skip: a game mod, unrelated to data or AI.
