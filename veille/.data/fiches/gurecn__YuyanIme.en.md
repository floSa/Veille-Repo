# gurecn/YuyanIme

> **Offline Chinese input keyboard for Android**, based on the Rime engine.

## The problem
Common Chinese keyboards demand too many permissions, and Rime remains hard to configure.

## What it actually does
Full and double pinyin, handwriting, strokes, English, with extensible lexicons.
One-handed or floating keyboard, clipboard, themes.
The README states it requests neither network nor storage and uploads nothing.

## How it is wired
```mermaid
flowchart TD
  ST["settings.gradle"] --> BG["app/build.gradle"]
  LV["libs.versions.toml"] --> BG
  GM[".gitmodules"] --> BG
  BG --> MF["AndroidManifest.xml"]
  MF --> BA["BaseApplication.kt"]
  MF --> MX["res/xml/method.xml"]
```

## Trying it
```sh
git clone git@github.com:gurecn/YuyanIme.git
git submodule update --init --recursive
```

## Cost and gotchas
Free, installable from the releases or Chinese stores. Building requires Android Studio, JDK 17 and a signing key. Known bugs on Xiaomi, Samsung and on orientation change.

## What it is not
Not a keyboard for French. Voice input is only planned in the design, not listed among the implemented features.

## Alternatives
None named as an alternative; the README cites the Tongwen keyboards and Fcitx5 for Android as sources of inspiration with known limits.

## For you
Skip unless you type in Chinese: no reusable building block for data or AI.
