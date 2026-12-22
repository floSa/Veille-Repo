# DP-Hridayan/aShellYou

> **ADB terminal on Android** to run commands on your own device or another.

## The problem
Running ADB commands normally requires a PC.

## What it actually does
Commands via Shizuku, root or wireless debugging, and to other devices over OTG.
File explorer, live logcat, favourites, output export.

## How it is wired
```mermaid
flowchart TD
  A["app/src"] --> N["core/navigation"]
  N --> SH["feature/shell"]
  N --> L["feature/logcat"]
  SH --> Z["core/shizuku"]
  SH --> AD["adblib"]
  AD --> LA["libadb"]
```

## Trying it
No documented install command: see the project wiki.

## Cost and gotchas
Shizuku or root for the local device.
A badly chosen command can damage the device; the author disclaims all liability.

## What it is not
Not a way to learn ADB: the basics are assumed.
Fastboot and the interactive shell are not finished.

## Alternatives
None named in the README.

## For you
Skip it: an Android developer tool, of no use in data or MLOps.
