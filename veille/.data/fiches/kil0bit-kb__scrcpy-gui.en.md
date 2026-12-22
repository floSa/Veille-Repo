# kil0bit-kb/scrcpy-gui

> **Graphical interface for scrcpy**, to control an Android phone from the computer.

## The problem
scrcpy is configured on the command line with many options to remember.

## What it actually does
Tauri and React application: wireless pairing, history, HID keyboard and mouse, webcam mode, virtual desktop, file and APK sending, updating of the scrcpy binary.

## How it is wired
```mermaid
flowchart TD
  A["src/App.tsx"] --> CP["ControlPanel.tsx"]
  CP --> H["useScrcpy.ts"]
  H --> C["commands.rs"]
  C --> L["lib.rs"]
  L --> S["shortcuts.rs"]
  L --> G["grab.rs"]
```

## Trying it
```bash
npm install
npm run tauri dev
npm run tauri build
```

## Cost and gotchas
Building requires Node 18+, Rust and the Tauri prerequisites. Enabling USB debugging opens the phone to the computer.

## What it is not
Not a replacement for scrcpy, which remains the engine. The README describes no automation or API.

## Alternatives
- scrcpy by Genymobile: the engine, usable on its own on the command line.

## For you
Skip: a comfort for mobile development, no data value.
