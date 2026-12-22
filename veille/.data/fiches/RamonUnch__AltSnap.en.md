# RamonUnch/AltSnap

> **Windows utility** to move and resize windows with the Alt key.

## The problem
On Windows, you have to aim at the title bar or the precise edge of a window to manipulate it.

## What it actually does
Alt and click anywhere in the window moves or resizes it.
Snapping, snap zones, blacklists, settings in `AltSnap.ini`.
A fork of AltDrag that injects nothing into other applications.

## How it is wired
```mermaid
flowchart TD
  main["altsnap.c"] --> hooks["hooks.c"]
  hooks --> snap["snap.c"]
  snap --> zones["zones.c"]
  main --> tray["tray.c"]
  tray --> cfg["config.c"]
```

## Trying it
```bash
make
make -fMakefileX64
```

## Cost and gotchas
Free. Antivirus software may flag the binaries; the author calls these false positives.

## What it is not
It is not a tiling window manager.
AltDrag's original documentation is not accurate for this fork.

## Alternatives
stefansundin/altdrag: the original project, cited by its documentation.

## For you
Skip for professional monitoring: a useful desktop comfort on Windows, unrelated to data.
