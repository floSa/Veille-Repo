# SpikeHD/Dorion

> Lighter **alternative Discord client**, with themes and plugins, for modest machines.

## The problem
The official client is heavy on low-powered or low-storage PCs.

## What it actually does
A Tauri application that opens Discord web and injects scripts into it.
Themes, shelter plugins and a choice of Vencord or Equicord, push to talk, game presence.
ARM builds for all platforms.

## How it is wired
```mermaid
flowchart TD
  M["main.rs"] --> W["window/mod.rs"]
  M --> F["tray, hotkeys, rpc"]
  W --> IR["injection_runner.rs"]
  IR --> PL["plugin.rs et theme.rs"]
  PL --> PR["processors CSS et JS"]
  IR --> TS["preinject.ts et postinject.ts"]
```

## Trying it
```bash
winget install --id SpikeHD.Dorion
pnpm install
pnpm tauri build
```

## Cost and gotchas
Free, Discord account required. Windows Defender may flag it. Compiling requires Node, PNPM and Rust.

## What it is not
It is not an official client: client modifications may raise questions under Discord's rules.
Outside Windows, external images and fonts do not load.

## Alternatives
None named in the README as a replacement.

## For you
Skip, since it is a messaging comfort unrelated to your job.
