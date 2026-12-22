# odtheking/OdinFabric

> **Fabric mod whose README describes neither its function nor its audience.**

## The problem
Not documented.
The README is limited to the project name.

## What it actually does
Fabric mod built with Gradle and the Kotlin DSL.
The code is in `src/main`, not detailed.
`jitpack.yml` is used for distribution; the tree is identical to that of odtheking/Odin.

## How it is wired
```mermaid
flowchart TD
  GW["gradlew"] --> WR["gradle/wrapper"]
  WR --> BG["build.gradle.kts"]
  ST["settings.gradle.kts"] --> BG
  GP["gradle.properties"] --> BG
  BG --> SRC["src/main"]
  BG --> JP["jitpack.yml"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
You need Java and Minecraft with Fabric. The mod's behaviour cannot be verified from the listing.

## What it is not
It is not a documented project.
Its use cannot be inferred without reading the code.

## Alternatives
None cited in the README.

## For you
Skip: no description and a game-related topic.
