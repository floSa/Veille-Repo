# phforner0/Xendroid-Plus

> Xbox 360 emulator for Android, derived from Xenia, for phones and controllers.

## The problem
Playing your Xbox 360 games on mobile requires a high-performance emulator with an interface suited to touch and controllers.

## What it actually does
Android application (ARM64, Vulkan, mainly Adreno/Turnip) that emulates the console. It applies per-game settings, an ARM64 JIT and performance measurements on a POCO F7. It adds a library, save states, HUD, FSR/CAS upscaling and Xbox Live or System Link multiplayer.

## How it is wired
```mermaid
flowchart LR
    A["APK Xendroid+"] --> B["Noyau Xenia"]
    B --> C["JIT ARM64"]
    B --> D["GPU Vulkan : Turnip"]
    A --> E["Réglages par jeu"]
    A --> F["Multijoueur : Netplay ou P2P"]
```
Simplified diagram based on the sheet, no diagram provided.

## Trying it
```bash
# Installer l'APK depuis la dernière release (Stable recommandée)
# Compiler depuis les sources (JDK 21, SDK et NDK Android)
./gradlew :app:assembleRelease
```

## Cost and gotchas
Free, but you need your own dumped games and a recent device (Snapdragon 8 Gen 2 recommended). Compatibility varies: some titles crash or show glitches.

## What it is not
Not a tool shipped with games: no game or firmware is distributed. The project is experimental, with 73 open issues.

## Alternatives
Xenia (the emulation base) and the original XenDroid project, both cited in the credits.

## For you
Ignore: game emulation unrelated to data, AI or MLOps work.
