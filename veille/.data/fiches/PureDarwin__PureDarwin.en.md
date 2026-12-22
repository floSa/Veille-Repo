# PureDarwin/PureDarwin

> **Operating system built on Apple's Darwin sources, for systems enthusiasts.**

## The problem
The Darwin sources published by Apple do not by themselves form a bootable, usable system.

## What it actually does
It targets x86_64 PCs and arm64 (QEMU and a few boards), with a Wayland and X11 desktop.
It provides its own AppKit, Foundation and CoreGraphics to launch unmodified macOS applications.
AMD, Intel and NVIDIA drivers and an elftrans layer for Linux binaries complete the whole.
Nix compiles everything and assembles the images, without an Apple SDK.

## How it is wired
```mermaid
flowchart TD
  FLK["flake.nix"] --> PKG["nix/pkgs"]
  TOO["tools"] --> KER["src/Kernel"]
  PKG --> TP["src/ThirdParty"]
  KER --> LIB["src/Libraries"]
  LIB --> FRA["src/Frameworks"]
  FRA --> USR["src/Userspace"]
  USR --> IMG["image.nix"]
```

## Trying it
```bash
nix build .#image-minimal
nix run .#vm
```

## Cost and gotchas
You need a Linux host with Nix and flakes; macOS compiles components but not the images.
Hardware support remains partial depending on the board (no wireless or GPU on some).

## What it is not
Not macOS nor an Apple product. Direct compilation with cmake is not supported, and the Apple M1 chip is still being ported.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it out of technical curiosity, since it is impressive systems work but with no direct use in AI or MLOps.
