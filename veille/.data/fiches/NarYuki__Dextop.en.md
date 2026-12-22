# NarYuki/Dextop

> **An Android app that creates a desktop on a virtual display from a phone.**

## The problem
Android's desktop mode varies across manufacturers and is often absent.

## What it actually does
Creates virtual displays, arranges windows and saves workspaces.
Handles touch, mouse, keyboard and a virtual gamepad.
Runs Debian 13 applications on arm64.
Offers Android Auto companions.

## How it is wired
```mermaid
flowchart TD
  L["lib/app_shell.dart"] --> A["android/app"]
  L --> X["lib/linux"]
  A --> C["android/cardex"]
  A --> H["android/hidden-stubs"]
  X --> T["third_party proot, virglrenderer"]
  Q["test"] --> L
```

## Trying it
```bash
git clone https://github.com/NarYuki/Dextop.git
cd Dextop
flutter pub get
flutter analyze
flutter test
flutter build apk --debug
```

## Cost and gotchas
Android 13+ (often 14+); several free GB for Linux.
Mostly complete on Samsung DeX, disabled on Xiaomi HyperOS.

## What it is not
It is not a reliable desktop on every device: it relies on hidden Android APIs.

## Alternatives
None named as a competitor in the README.

## For you
Skip it for work, as it is a mobile convenience with no data or MLOps use.
