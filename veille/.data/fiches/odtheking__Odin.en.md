# odtheking/Odin

> **Fabric mod with no description, whose README is limited to the mention OdinFabric.**

## The problem
Not documented.
Nothing indicates the need it targets.

## What it actually does
Mod built by Gradle with the Kotlin DSL.
All the code is in `src/main`, tree not provided.
Publishing goes through `jitpack.yml`.

## How it is wired
```mermaid
flowchart TD
  GW["gradlew"] --> WR["gradle-wrapper.properties"]
  WR --> BG["build.gradle.kts"]
  ST["settings.gradle.kts"] --> BG
  GP["gradle.properties"] --> BG
  BG --> SRC["src/main"]
  BG --> JP["jitpack.yml"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
You need Java and Minecraft with Fabric. Nothing says what the mod changes.

## What it is not
It is not a project that can be assessed from its README.
It appears to duplicate odtheking/OdinFabric.

## Alternatives
None cited in the README.

## For you
Skip: no material and a topic out of scope.
