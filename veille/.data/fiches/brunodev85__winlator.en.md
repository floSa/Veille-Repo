# brunodev85/winlator

> **Android application** running Windows x86_64 software with Wine and Box86/Box64.

## The problem
Windows games and programs do not run on an ARM phone.

## What it actually does
Runs Wine with Box86/Box64 binary translation, installable graphics components (DXVK, VKD3D, Turnip), an ALSA audio bridge and per-game control profiles. Installation is by APK.

## How it is wired
```mermaid
flowchart TD
  APK["APK"] --> APP["app"]
  APP --> IN["input_controls"]
  APP --> W["Wine"]
  W --> B["Box86/Box64"]
  W --> DX["DXVK / VKD3D"]
  DX --> G["Turnip et graphismes Android"]
  W --> AL["android_alsa"]
```

## Trying it
No documented command: download `Winlator_11.2.apk` from the releases, then wait for the installation on launch.

## Cost and gotchas
Free. Stability depends on the game and requires tuning (Box64 preset, environment variables). APK installed outside the store.

## What it is not
No guaranteed compatibility: .NET or Unity games may require adjustments. The `app` code does not appear in the analyzed tree.

## Alternatives
Not documented.

## For you
Skip, since it is an Android gaming tool with no data or AI application.
