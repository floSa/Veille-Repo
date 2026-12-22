# GeyserMC/Geyser

> **Proxy** that lets Minecraft Bedrock players join Java servers.

## The problem
The two editions of Minecraft use incompatible protocols.
Players cannot share a server.

## What it actually does
Translates packets between the Bedrock client and the Java server, tracking sessions and world state.
Handles skins, resource packs, commands and extensions.
Several platform adapters allow it to be hosted.

## How it is wired
```mermaid
flowchart TD
  B["Client Bedrock"] --> P["Platform Adapters"]
  P --> R["Geyser Runtime"]
  R --> N["Protocol Bridge"]
  N --> J["Serveur Java"]
  N --> S["Session Manager"]
  E["Extension Manager"] --> EV["Event Bus"]
```

## Trying it
```bash
git submodule update --init --recursive
gradlew build
```
Ready-to-use binaries are on the website.

## Cost and gotchas
Free, MIT. Actual requirement: Java and a Minecraft Java server to join.

## What it is not
Not everything works perfectly: movement and some entity flags remain imperfect.
Some differences between editions cannot be fixed.

## Alternatives
DragonProxy: a pioneer of protocol translation, cited in the acknowledgements.

## For you
Skip: a service for players, outside your scope.
