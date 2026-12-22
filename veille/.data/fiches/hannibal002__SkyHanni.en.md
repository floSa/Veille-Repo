# hannibal002/SkyHanni

> Fabric mod adding visual aids and reminders to Minecraft's Hypixel SkyBlock mode.

## The problem
Hypixel SkyBlock displays a lot of information that is hard to follow in game.

## What it actually does
Adds information overlays, chat reminders and highlighting of items and creatures.
Customizes scoreboard, player list and chat.
The Kotlin code builds for several Minecraft versions.

## How it is wired
```mermaid
flowchart TD
  BSR["buildSrc"] --> BG["build.gradle.kts"]
  BG --> SC["stonecutter.gradle.kts"]
  SC --> VR["versions/"]
  BG --> MN["src/main"]
  TS["src/test"] --> MN
  DT["detekt/"] --> MN
```

## Trying it
No documented command: follow the installation guide, then type `/sh` in game.

## Cost and gotchas
Minecraft with Fabric and an account on the Hypixel server.

## What it is not
It is not a mod for classic Minecraft.

## Alternatives
No alternative named in the README.

## For you
Ignore: gaming comfort, no professional use.
