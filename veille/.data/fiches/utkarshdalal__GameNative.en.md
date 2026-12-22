# utkarshdalal/GameNative

> **Android application** that runs locally the PC games you own on Steam, Epic and GOG.

## The problem
Playing your PC library on mobile usually goes through streaming.

## What it actually does
Signs in to the stores, downloads the games and launches them in compatibility containers.
Syncs cloud saves and applies known configurations.
Handles controllers, touch and additional content.

## How it is wired
```mermaid
flowchart TD
  ACT["MainActivity.kt"] --> ST["SteamService.kt"]
  ST --> DL["GameDownloadService.kt"]
  ST --> DB["PluviaDatabase.kt"]
  ACT --> CT["ContainerStorageManager.kt"]
  BT["SteamBootstrap.kt"] --> PR["proot"]
  PR --> VK["Rendu Vulkan"]
```

## Trying it
No documented command: install the APK of the latest version, sign in and install a game.

## Cost and gotchas
You must own the games and have a store account. Not all of them work.
Anonymous PostHog statistics, partly mandatory (launches, FPS, configuration).

## What it is not
Neither cloud gaming nor a source of free games.

## Alternatives
No alternative named in the README.

## For you
Skip, since this is gaming use with no link to your job.
