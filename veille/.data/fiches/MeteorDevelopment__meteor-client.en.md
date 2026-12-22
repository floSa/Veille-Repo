# MeteorDevelopment/meteor-client

> Utility Fabric mod for so-called anarchy Minecraft servers.

## The problem
These rule-free servers push players to equip themselves with automation and visual aids.

## What it actually does
Toggleable modules that react to game events and change behavior or rendering.
Commands, interface, HUD, waypoints, accounts, proxies, movement via Baritone.
Addons extend the client.

## How it is wired
```mermaid
flowchart TD
  M["MeteorClient.java"] --> A["AddonManager.java"]
  M --> S["System.java"]
  M --> MO["Modules.java"]
  C["Commands.java"] -.-> MO
  G["GuiTheme.java"] -.-> MO
  P["PathManagers.java"] --> B["Baritone adapter"]
```

## Trying it
```bash
./gradlew build
```

## Cost and gotchas
Free, GPL-3.0; donations with perks. This kind of aid is generally forbidden on ordinary servers.

## What it is not
Not a mod meant for all servers.
Not reusable in a closed-source project.

## Alternatives
- Baritone: for automated movement only, mentioned in the credits.

## For you
Skip it: video game cheating, of no professional interest.
