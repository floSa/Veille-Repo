# input-leap/input-leap

> **Software keyboard-mouse switch to control several computers with a single set of peripherals.**

## The problem
Working on several machines forces you to multiply keyboards or buy a KVM box.

## What it actually does
Fork of Barrier: a server captures keyboard and mouse and sends them to the clients when the mouse crosses the edge of the screen. Shares the clipboard, works on Windows, macOS, Linux and BSD, with a Qt interface.

## How it is wired
```mermaid
flowchart TD
  gui["src/gui"] --> srv["src/server"]
  gui --> cli["src/client"]
  lib["src/lib"] --> srv
  lib --> cli
  test["src/test"] --> lib
```

## Trying it
No command documented: install on each machine, designate a server and place the screens in the interface.

## Cost and gotchas
Archived repository. Clipboard not handled on Linux with Wayland, drag and drop absent on Linux, limited UTF-8.

## What it is not
Not compatible with Synergy, not a remote desktop: the image is not transmitted.

## Alternatives
- Barrier: original project, considered unmaintained by the README.
- Synergy: the product the lineage comes from.

## For you
Skip: an archived repository will receive no more fixes for a tool that carries your keystrokes.
