# kksimp/Mac.apk

> Runs Android applications on Apple Silicon Macs, without an emulator or virtual machine.

## The problem
Launching an Android application on a Mac usually goes through a heavy emulator.

## What it actually does
Reimplements the Android environment on top of macOS; each application is a native process.
Installs APKs and creates a macOS bundle.
Alpha version, partial compatibility.

## How it is wired
```mermaid
flowchart TD
  IC["InstallCore.swift"] --> BG["BundleGenerator.swift"]
  BG --> AS["AppStubMain.swift"]
  AS --> RJ["runtime/java"]
  RJ --> RC["runtime/src"]
  RC --> AG["angle-prebuilt"]
  RJ --> SK["skia-prebuilt"]
```

## Trying it
No documented command: drag the application from the disk image, then install the runtime.

## Cost and gotchas
Free, AGPL-3.0 with a commercial licence on request. macOS 26.4 or later; an APK runs without a sandbox with your rights.

## What it is not
Not an emulator, and not compatible with every APK.
No Intel support.

## Alternatives
No alternative repository named in the README.

## For you
Skip: a Mac-only alpha, with a real security risk.
