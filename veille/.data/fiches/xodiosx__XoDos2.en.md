# xodiosx/XoDos2

> **A Linux desktop on Android without root, with Wine for Windows programs.**

## The problem
Getting a complete Linux environment on a phone without root or conflict with Termux.

## What it actually does
A Flutter application that launches a rootfs through proot, with X11 or VNC display.
Wine and Box64 run x86-64 Windows programs.
Touch and gamepad controls.

## How it is wired
```mermaid
flowchart TD
  M["lib/main.dart"] --> P["lib/pages.dart"]
  M --> MA["MainActivity.kt"]
  MA --> J["jniLibs - proot busybox"]
  P --> X["x11_flutter"]
  P --> V["avnc_flutter"]
  J --> R["extra/rootfs"]
```

## Trying it
```bash
git clone https://github.com/xodiosx/XoDos2.git && cd XoDos2 && flutter build apk --target-platform android-arm64 --split-per-abi
```

## Cost and gotchas
Free, but with no declared license despite the "open source" mention.
Android 12+ may kill the processes; an exception has to be configured.

## What it is not
Not a full virtual machine.
The advertised performance is not measured in the README.

## Alternatives
- Termux: the environment XoDos says it does not conflict with.

## For you
Skip: a mobile curiosity without a license, unsuited to data or ML work.
