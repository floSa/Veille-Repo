# markterence/discord-quest-completer

> A Windows **application** that simulates a game to complete Discord quests without installing it.

## The problem
Some quests require running a large game for fifteen minutes.

## What it actually does
Creates small dummy executables carrying the name Discord's detection expects.
The list of verified games comes from the Discord API or an embedded copy.
Vue interface, Tauri commands in Rust, and Rich Presence activity.

## How it is wired
```mermaid
flowchart TD
  HOME["HomeView.vue"] --> CAT["fetch-gamelist.ts"]
  HOME --> TAURI["lib.rs"]
  TAURI --> RUN["runner.rs"]
  RUN --> DUMMY["src-win/main.cpp"]
  TAURI --> RPC["rpc.rs"]
  RPC --> DISCORD["Client Discord"]
```

## Trying it
```bash
pnpm install
pnpm build:runner:win && pnpm copy:runner:win
pnpm tauri dev
```

## Cost and gotchas
Free, but it deceives Discord's detection: risk of account suspension, which the author does not cover. WebView2 required before Windows 11.

## What it is not
Not a way to play: no game is launched.
Streaming quests are not tested.

## Alternatives
Not documented in the visible text of the README.

## For you
Skip it: it circumvents a service's rules, exposes your account and brings nothing to data or AI work.
