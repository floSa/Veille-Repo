# Crystaelix/Create-Simurail

> **Train mod** for Minecraft, based on Create and Sable.

## The problem
Not documented: the README contains only the project name.

## What it actually does
Judging from the code, a train mod built by Gradle from `src/main`.
JitPack publishes the artifact and a Python script produces the changelog.

## How it is wired
```mermaid
flowchart TD
  A["settings.gradle"] --> B["build.gradle"]
  C["gradle.properties"] --> B
  B --> D["src/main/"]
  D --> E["resources"]
  B --> F["jitpack.yml"]
  G["generate_changelog.py"] --> H["changelog.md"]
```

## Trying it
No command documented.

## Cost and gotchas
Java required, as well as the Create and Sable mods.

## What it is not
It is not a documented project: the gameplay features are not described.

## Alternatives
None named in the README.

## For you
Skip, because it is a game mod without documentation.
