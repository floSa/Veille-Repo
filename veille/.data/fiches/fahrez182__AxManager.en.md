# fahrez182/AxManager

> **Android manager** giving shell or root rights to apps and plugins.

## The problem
Without root, advanced system settings and actions stay out of reach of apps.

## What it actually does
It starts a server with `shell` rights (wireless debugging, computer, OTG) or `root`.
Magisk-style plugins with a web interface, per-app permissions tied to the signing certificate.
Shizuku-compatible API, console and system settings editor.

## How it is wired
```mermaid
flowchart TD
  M["manager/src"] --> A["api"]
  A --> S["server/src"]
  ADB["adb/src"] --> S
  R["reignite/src"] --> S
  P["plugins/build.py"] --> T["plugins/test_function"]
  S --> T
```

## Trying it
```bash
git clone --recurse-submodules https://github.com/fahrez182/AxManager.git
cd AxManager
./gradlew :manager:assembleDebug
adb install manager/build/outputs/apk/debug/manager-debug.apk
```

## Cost and gotchas
Android 8 minimum, 11 for wireless debugging. Granting privileged rights to apps or plugins is a real risk.

## What it is not
Not a rooting tool. Axeron API applications older than version 3.0 no longer connect.

## Alternatives
- Shizuku: the cited starting point, better established as an API reference.

## For you
Ignore it: Android tinkering, nothing for data or MLOps.
