# DmNote-App/DmNote

> Customisable key display to overlay on a game, for streamers.

## The problem
Showing live the keys pressed during a rhythm game.

## What it actually does
Displays key presses in real time with counters, KPS statistics and note effects.
Editable key layout, CSS, plugins and presets.
Overlay window or OBS browser source. React frontend, Tauri backend.

## How it is wired
```mermaid
flowchart TD
  VT["vite.config.ts"] --> RN["src/renderer"]
  RN --> TY["src/types"]
  RN --> PG["plugin"]
  RN --> RS["src-tauri/src"]
  CP["capabilities"] --> RS
  RS --> CR["src-tauri/crates"]
```

## Trying it
```bash
git clone https://github.com/DmNote-App/DmNote.git
cd DmNote
npm install
npm run tauri:dev
```

## Cost and gotchas
Free, GPL-3.0. Windows and macOS (permissions to grant); an untrusted plugin is dangerous, and ASIO compilation requires LLVM.

## What it is not
No official Linux version, only a community fork.
Documentation mainly in Korean.

## Alternatives
No alternative repository named in the README.

## For you
Skip it: a streaming accessory, of no benefit to a data or AI profile.
