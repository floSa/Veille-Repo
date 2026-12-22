# WinNative-Emu/WinNative

> **Android application that runs Windows games and retro consoles.**

## The problem
x86_64 PC games do not run natively on an Android phone.

## What it actually does
Runs Windows games on Android, in the line of Winlator.
Integrates Dolphin, ARMSX2 and libretro cores, plus frame generation.
Four variants change the package name to force performance modes.

## How it is wired
```mermaid
flowchart TD
  N3["tools/linuxfs"] --> A1["app/src"]
  N1["audio_plugin"] --> A1
  N2["android_sysvshm"] --> A1
  A1 --> E1["dolphin/vendored"]
  A1 --> E2["armsx2/src"]
  A1 --> A3["framegen/src"]
```

## Trying it
No documented command: install the APK from the releases, let the ImageFS install, add games.

## Cost and gotchas
Free. The repository is archived, so no follow-up is expected. Some variants spoof the name of other applications to get a higher frequency.

## What it is not
It is not a maintained project nor a promise of per-game compatibility. Games are not provided.

## Alternatives
- brunodev85 (Winlator): the base cited in the credits, with no precise repository name.

## For you
Skip it, as this is game emulation on an archived repository.
