# Ahmed-Abousaif/Omnidroid

> **Multi-console Android emulator based on Libretro, designed for gamepads and handhelds.**

## The problem
Playing several consoles on mobile means juggling between emulators.

## What it actually does
A Lemuroid fork advertised for 45 systems, with cores downloaded on demand.
Native Vulkan and OpenGL engine, gamepad navigation.
Syncs saves, handles achievements, rewind and cheat codes.

## How it is wired
```mermaid
flowchart TD
  app["omnidroid-app"] --> shared["retrograde-app-shared"]
  meta["metadata-libretro-db"] --> shared
  shared --> util["retrograde-util"]
  app --> touch["omnidroid-touchinput"]
  app --> cons["modules ps3, vita, switch"]
  aar["libretrodroid"] --> app
```

## Trying it
```bash
./gradlew :omnidroid-app:compileFreeDynamicDebugKotlin
./gradlew :omnidroid-app:assembleFreeDynamicDebug
```

## Cost and gotchas
Android 7 minimum; some consoles require a BIOS or keys that you provide.
Building needs JDK 17, the NDK and large submodules.

## What it is not
No games or BIOS provided.
Cloud sync is reserved for the Play version.

## Alternatives
- Lemuroid: the original project, more restrained, whose saves Omnidroid imports.

## For you
Skip: an emulation hobby, with no component reusable for your data or AI work.
