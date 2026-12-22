# fcitx5-android/fcitx5-android

> **Input method** Fcitx5 ported to Android, for typing Chinese or Japanese among others.

## The problem
Proprietary Android keyboards raise privacy questions and limit the input engines.

## What it actually does
Virtual keyboard with candidates, clipboard, themes, emoji and symbols.
Engines added through APK plugins: rime, anthy, chewing, hangul.
Candidate window with a physical keyboard.

## How it is wired
```mermaid
flowchart TD
  UI["app/src"] --> L5["lib/fcitx5"]
  L5 --> C["lib/common"]
  L5 --> I["lib/libime"]
  R["plugin/rime"] --> PB["lib/plugin-base"]
  H["plugin/hangul"] --> PB
  PB --> C
```

## Trying it
```bash
git clone git@github.com:fcitx5-android/fcitx5-android.git
git submodule update --init --recursive
./gradlew installDebug
```
APKs are published on GitHub, F-Droid and Google Play.

## Cost and gotchas
Free, LGPL-2.1. The Google Play signature differs from the others: no cross-upgrade. Building needs the Android SDK and NDK.

## What it is not
The keyboard layout is not yet customisable.
The clipboard only handles plain text.

## Alternatives
not documented in the README.

## For you
Ignore it unless you type Asian languages on Android: no data use.
