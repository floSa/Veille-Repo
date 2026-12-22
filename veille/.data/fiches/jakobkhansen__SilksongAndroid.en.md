# jakobkhansen/SilksongAndroid

> **Android port of Hollow Knight Silksong, compiled on the device, for owners of the game.**

## The problem
Silksong is not provided for Android.
Porting it usually requires a PC, Unity and manual steps.

## What it actually does
The APK retrieves your game files (Steam, GOG or manual copy), downloads the Unity toolchain and compiles to IL2CPP arm64 with Vulkan.
Handles dual screen, cloud saves and BepInEx 5 mods (beta).
The APK contains no game content.

## How it is wired
```mermaid
flowchart TD
  UI["SetupActivity.kt"] --> DL["SteamSession.kt et GogInstaller.kt"]
  DL --> CONV["Il2cppConverter.kt et NativeBuild.kt"]
  CONV --> SH["build-il2cpp.sh"]
  SH --> BS["tools/bundle-surgery"]
  BS --> GA["GameActivity.java"]
  MODS["Mods.kt"] --> MW["tools/mod-weaver"]
  MW --> PATCH["tools/silksong-patches"]
```

## Trying it
```bash
make player     # une fois : module lecteur Android d'Unity
make surgery    # une fois : construit bundle-surgery
make dev        # reconstruit et installe
```

## Cost and gotchas
You need to own the game, about 8 GB free and 20 to 30 minutes of compilation on a Snapdragon 8 Gen 2. Compiling the APK from source requires the Android SDK, JDK 17 and .NET 8.

## What it is not
It is neither an official port nor a copy of the game.
Mod support is in beta and, according to the author, a good part of the code was written with the help of an AI, reviewed and tested on real hardware.

## Alternatives
None cited in the README.

## For you
Skip for your profile: it is a mobile game project, unrelated to data or AI.
