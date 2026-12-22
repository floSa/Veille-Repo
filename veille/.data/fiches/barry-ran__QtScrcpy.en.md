# barry-ran/QtScrcpy

> **Desktop application** that displays and controls Android devices over USB or network, without root.

## The problem
Handling a phone from a PC, or driving several, is tedious without a controllable screen mirror.

## What it actually does
Takes scrcpy and rebuilds it with Qt: display, keyboard and mouse control, recording and screenshots.
Scripts map keys to touch gestures.
Group control acts on several devices; copy-paste, file sending and APK installation are possible.
Nothing is installed on the device.

## How it is wired
```mermaid
flowchart TD
  A["Appareil Android"] --> B["ADB et scrcpy-server"]
  B --> C["QtScrcpyCore"]
  C --> D["Décodage FFmpeg"]
  D --> R["Rendu OpenGL"]
  U["Interface Qt"] --> K["keymap"]
  K --> C
```

## Trying it
```bash
git clone --recurse-submodules git@github.com:barry-ran/QtScrcpy.git
./ci/linux/build_for_linux.sh "Release"
```
Prebuilt archives are available in the Releases.

## Cost and gotchas
Free, Android 5.0 minimum, ADB debugging to be enabled.
Qt 5.12 at least to build. The README also promotes QuickMirror, a separate software with a limited free version. 635 issues.

## What it is not
Not an Android emulator: you need a real or already reachable device.
Sound depends on sndcpy and Android 10 or later.

## Alternatives
- Genymobile/scrcpy: the original project that this one rewrites.

## For you
Handy for demonstrating or testing a mobile application with an on-device model; otherwise scrcpy is probably enough.
