# AndronixApp/AndronixOrigin

> **Linux distribution installer** with a desktop on Android, without root, via Termux and PRoot.

## The problem
Getting a complete Linux environment on a phone without rooting it is laborious to set up.

## What it actually does
A Go binary checks the device, applies fixes and verifies every download by sha256.
Nine free distributions, XFCE, LXQt, MATE or KDE desktops via Termux:X11 or VNC.
Resumes an interrupted installation; Python, Node, Java or Go packs.

## How it is wired
```mermaid
flowchart TD
  A["Application Andronix"] --> B["Termux"]
  B --> C["get.sh"]
  C --> D["andronix install"]
  D --> E["dl.andronix.app"]
  D --> F["distro sous proot"]
  F --> G["Termux:X11"]
```

## Trying it
```bash
curl -fsSL https://dl.andronix.app/get.sh -o $PREFIX/tmp/get.sh && sh $PREFIX/tmp/get.sh install debian --de xfce
andronix desktop debian
```

## Cost and gotchas
Android 7 or later, 2 to 4 GB of RAM. The Modded editions are paid.
Anonymous telemetry enabled by default: `andronix telemetry off` turns it off.

## What it is not
Not a virtual machine: no Docker, no Snap, no GPU acceleration.
The Modded images are not in the repository.

## Alternatives
No alternative named in the README.

## For you
Skip it for data work: without GPU or Docker, a phone does not replace a work machine.
