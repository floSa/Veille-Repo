# PaperMC/Velocity

> Minecraft server proxy with a plugin API, for game network administrators.

## The problem
Linking several Minecraft servers behind a single address requires a proxy.

## What it actually does
Handles player connections and routes them to Paper, Sponge, Fabric or Forge.
Exposes a plugin API.
Uses native code for compression.

## How it is wired
```mermaid
flowchart TD
  ROOT["build.gradle.kts"] --> BL["build-logic"]
  ROOT --> PR["proxy/"]
  PR --> API["api/"]
  PR --> NS["native/src"]
  NB["build-support"] --> NS
```

## Trying it
```bash
./gradlew build
```

## Cost and gotchas
Java required. `-all` JAR in `proxy/build/libs`, configuration generated on first launch.

## What it is not
Not a game server: an intermediary.

## Alternatives
None named in the README.

## For you
Skip: game hosting, unrelated to data or MLOps.
