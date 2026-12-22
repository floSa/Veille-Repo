# FirmamentMC/Firmament

> **Fabric mod** for Minecraft aimed at Hypixel SkyBlock players: items, recipes, storage.

## The problem
In game, it is hard to find items, recipes and the contents of your chests.
Players want this information without leaving the game.

## What it actually does
List of all SkyBlock items and viewer for crafting and forge recipes.
Full storage view and overlay, waypoints to characters.
Slot locking, HUD editor and texture pack support.
Configuration via `/firm config` or `/jarvis options`.

## How it is wired
```mermaid
flowchart TD
LV["gradle/libs.versions.toml"] --> BG["build.gradle.kts"]
BG --> MAIN["src/main"]
COMPAT["src/compat"] --> MAIN
TP["src/texturePacks"] --> MAIN
TR["translations/en_us.json"] --> MAIN
WEB["web"] --> API["src/api"]
API --> MAIN
```

## Trying it
```bash
./gradlew :build
```

## Cost and gotchas
Java 21 to compile; Fabric API and Fabric Language Kotlin required, plus REI, Architectury and Cloth Config for the item list.
License mostly GPL-3.0-or-later, some assets under Creative Commons: check file by file.

## What it is not
Not affiliated with NotEnoughUpdates despite the history.
The feature list is not kept exhaustive.

## Alternatives
- Skyblocker: feature-rich SkyBlock mod, recommended by the README as a complement.
- DulkirMod-Fabric: versatile SkyBlock mod, also recommended as a complement.

## For you
Skip, since it is a game mod with no professional data or AI use.
