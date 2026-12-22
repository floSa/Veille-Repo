# wxxsfxyzm/InstallerX-Revived

> **A replacement Android package installer, with profiles and privileged modes.**

## The problem
The system installer handles split formats poorly and offers little control.

## What it actually does
Installs APK, APKS, APKM, XAPK and ZIP archives, in batches.
Relies on Root, Shizuku or Dhizuku for privileged operations.
Applies profiles, blocklists and signature checks.

## How it is wired
```mermaid
flowchart TD
  APP["app/src"] --> HID["hidden-api"]
  APP --> PROC["app-process"]
  APP --> SCH["app/schemas"]
  BP["baselineprofile"] --> APP
  PLUG["build-plugins"] --> APP
```

## Trying it
```bash
./gradlew assembleUnstableDebug
```

## Cost and gotchas
Free under GPL-3.0. Building requires JDK 25 and a GitHub Packages token.
Some features require Root or Shizuku; manufacturer ROMs may block them.

## What it is not
Not an app store.
Replacing the system installer is a high-risk operation.

## Alternatives
No alternative named in the README.

## For you
Skip: an Android tool for advanced users, outside your field.
