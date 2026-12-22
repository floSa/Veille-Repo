# samhenrigold/LightTouchMac

> **Mac emulator for old iPhones, iPod touches and iPads with their original firmware.**

## The problem
Old Apple devices and their period apps become impossible to run.

## What it actually does
Boots Apple firmware in an emulator: home screen, apps, Wi-Fi, photos.
Simulates the cellular network on iPhones.
Includes a ready-to-use iPod touch and downloads the other firmwares, verifying their checksums.
Most versions are marked experimental.

## How it is wired
```mermaid
flowchart TD
  UI["LightTouchMac/UI"] --> FE["Features"]
  FE --> LIB["Library"]
  LIB --> CORE["LightTouchCore"]
  CORE --> FW["FirmwareKit"]
  CORE --> HR["HostRuntime"]
  HR --> DR["DeviceRuntime"]
  LIB --> SRV["LightTouchServices"]
```

## Trying it
```bash
xcodebuild test -project LightTouchMac.xcodeproj -scheme LightTouchMac -testPlan Unit
```
For everyday use: download `Light Touch.app` from the Releases.

## Cost and gotchas
macOS 14.4 or later; the firmware comes from Apple or public archives.
GPL-2.0 license; project written with agentic coding tools.

## What it is not
No Windows, Linux or web version, and no device newer than those listed: such requests are closed.

## Alternatives
No alternative repository named in the README.

## For you
Skip: a retro-computing curiosity, unrelated to your data or AI projects.
