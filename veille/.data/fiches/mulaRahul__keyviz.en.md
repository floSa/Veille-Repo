# mulaRahul/keyviz

> **Displays on screen** keys and clicks, for tutorials, demonstrations and presentations.

## The problem
During a demonstration, the audience does not see the shortcuts used.
Announcing them aloud breaks the rhythm.

## What it actually does
Captures keys and mouse actions in real time and overlays them on screen.
Style, filters, history, position and animations are adjustable.
A Rust backend (Tauri) sends the events to a React interface.

## How it is wired
```mermaid
flowchart TD
  CR["crates : capture"] --> LIB["src-tauri/src/lib.rs"]
  LIB --> ST["stores : key_event.ts"]
  ST --> PG["pages : visualization.tsx"]
  PG --> KO["key-overlay.tsx"]
  PG --> MI["mouse-indicator.tsx"]
  SET["settings.tsx"] --> ST
```

## Trying it
```bash
git clone https://github.com/mulaRahul/keyviz.git
cd keyviz
npm install
npx tauri build
```

## Cost and gotchas
On macOS, Input Monitoring and Accessibility permissions are mandatory.
On Linux: X11 only, to be compiled yourself with Node and Tauri.

## What it is not
Not a screen recorder. Wayland is not mentioned.

## Alternatives
None named in the README.

## For you
Ignore for data work; keep in mind only if you record tutorials.
