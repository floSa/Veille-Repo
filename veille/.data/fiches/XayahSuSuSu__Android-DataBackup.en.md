# XayahSuSuSu/Android-DataBackup

> **Open source Android data backup application for rooted devices.**

## The problem
Without root, the data of Android applications cannot be fully backed up.

## What it actually does
Backs up with root (Magisk, KernelSU, APatch), with multi-user support.
Offers upload to the cloud.
The repository holds the current version and a rewrite.

## How it is wired
```mermaid
flowchart TD
  APP["source/app"] --> FEAT["source/feature"]
  FEAT --> CORE["source/core"]
  CORE --> NAT["source/native"]
  NAPP["source-next/app"] --> NNAT["source-next/native"]
  NAPP --> HID["source-next/hiddenapi"]
```

## Trying it
No command documented in the README: APK on F-Droid, IzzyOnDroid or the Releases.

## Cost and gotchas
Free under GPL-3.0; root is mandatory.

## What it is not
Not a backup tool for a non-rooted phone.
The claimed "100%" integrity is not backed by any detail in the README.

## Alternatives
speed-backup: the script the application was derived from.

## For you
Skip it: phone backup, unrelated to data or AI.
