# legendsayantan/Extendroid

> Android **multitasking manager** with resizable floating windows, via Shizuku.

## The problem
Android handles several apps side by side poorly on a small screen.

## What it actually does
Opens any app in a popup window you can move and resize, minimizes without closing with a live preview, keeps apps active with the screen off. Echo remote access in beta.

## How it is wired
```mermaid
flowchart TD
  SG["settings.gradle.kts"] --> AB["app/build.gradle.kts"]
  LV["libs.versions.toml"] --> AB
  PG["proguard-rules.pro"] --> AB
  AB --> SRC["app/src"]
  AB --> APK["app/release/app-release.apk"]
```

## Trying it
No documented command: install the APK and follow the setup on the home screen.

## Cost and gotchas
Free. Android 10 minimum and Shizuku mandatory; additional popup permission on Xiaomi.

## What it is not
It is not an official Android desktop mode. The `master` branch is a rewrite; the old version is on `legacy`.

## Alternatives
None cited in the README.

## For you
Skip it: mobile comfort of no interest to a data profile.
