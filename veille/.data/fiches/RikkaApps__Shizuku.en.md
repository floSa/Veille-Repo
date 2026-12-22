# RikkaApps/Shizuku

> **Android gateway** giving applications access to system APIs through ADB or root.

## The problem
Launching `su` commands from an application is slow, fragile and requires root.

## What it actually does
The user starts a server with root or ADB.
Authorized applications receive a Binder and their calls are relayed to the system server.
A manager controls the permissions.

## How it is wired
```mermaid
flowchart TD
  UI["HomeActivity.kt"] --> S["StarterActivity.kt"]
  S --> L["ServiceStarter.java"]
  L --> SV["ShizukuService.java"]
  APP["application cliente"] --> SV
  SV --> SYS["system server"]
  SV --> CF["ShizukuConfigManager.java"]
```

## Trying it
```bash
git clone --recurse-submodules
gradle :manager:assembleDebug
```

## Cost and gotchas
ADB permissions are limited and vary with the Android version. Only authorize trusted applications. Last push in June 2025.

## What it is not
Not a root tool. Hidden APIs change across Android versions and have been restricted since Android 9.

## Alternatives
Shizuku-API: a companion repository to integrate it, not a competitor.

## For you
Skip: infrastructure for Android developers, outside your field.
