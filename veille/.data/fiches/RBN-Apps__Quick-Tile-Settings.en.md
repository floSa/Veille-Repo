# RBN-Apps/Quick-Tile-Settings

> **Android application** adding quick tiles for private DNS and USB debugging.

## The problem
Changing the private DNS or enabling USB debugging means digging through Android settings. You also forget to disable debugging after use.

## What it actually does
Two tiles cycle through chosen states, including predefined or custom DNS servers, with automatic revert after a delay. DNS can switch depending on the VPN or network type. App shortcuts serve Tasker or Samsung routines.

## How it is wired
```mermaid
flowchart TD
  toml["gradle/libs.versions.toml"] --> racine["build.gradle.kts"]
  racine --> app["app/build.gradle.kts"]
  app --> src["app/src : tuiles et UI Compose"]
  lic["app/license-config"] --> src
  src --> store["fastlane/metadata"]
```

## Trying it
```bash
adb shell pm grant com.rbn.qtsettings android.permission.WRITE_SECURE_SETTINGS
git clone https://github.com/RBN-Apps/Quick-Tile-Settings.git
```

## Cost and gotchas
Android 9 minimum. The `WRITE_SECURE_SETTINGS` permission must be granted through ADB, Shizuku or root, otherwise the tiles do not work.

## What it is not
It is neither a VPN nor an ad blocker: the application toggles system settings, filtering comes from the chosen DNS.

## Alternatives
None compared in the README, which only cites Joshua Wolfsohn's Private DNS Quick Tile application as inspiration.

## For you
Skip for your data work: a personal phone utility, worth keeping only if you often enable ADB.
