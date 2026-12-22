# reveny/Android-Native-Root-Detector

> **Android application** that detects whether the device is rooted, using native code.

## The problem
Whether a phone is rooted is not directly visible.

## What it actually does
The README only says the tool detects root and is downloaded from the releases.
The code lives in an `app` module, and `update.json` is used to signal new versions.
The detection methods are not documented.

## How it is wired
```mermaid
flowchart TD
  set["settings.gradle"] --> mod["app/build.gradle"]
  libs["libs.versions.toml"] --> mod
  mod --> src["app/src"]
  pro["proguard-rules.pro"] --> src
  src --> upd["update.json"]
```

## Trying it
No command documented: download the latest version from the releases.

## Cost and gotchas
Free. You install an APK from an individual author with no description of what it collects.

## What it is not
It is not a rooting tool.
The result is no security guarantee: the detection limits are not described.

## Alternatives
No alternative named in the README.

## For you
Skip it: unrelated to data and too poorly documented to serve as a reference.
