# openfootmanager/openfootmanager

> **Free game** of football club management, for fans of the genre and contributors.

## The problem
Football management games are closed and tied to licensed databases.
You cannot shape your own universe.

## What it actually does
It simulates matches with text commentary, manages squad, transfers, training and scouting.
The save is local in SQLite, with a Tauri and React desktop interface.
The world is made of data that you write and share.

## How it is wired
```mermaid
flowchart TD
  APP["src/App.tsx"] --> COMP["src/components"]
  COMP --> HOOK["src/hooks"]
  HOOK --> STORE["src/store"]
  HOOK --> SERV["src/services"]
  SERV --> TAU["src-tauri/src"]
  TAU --> CR["src-tauri/crates"]
```

## Trying it
```bash
git clone https://github.com/openfootmanager/openfootmanager.git
cd openfootmanager
npm install
npm run tauri dev
```

## Cost and gotchas
Free, but you need Rust, Node 18 and the Tauri dependencies. On Linux, the proprietary NVIDIA driver may give a blank window.

## What it is not
Not a finished game: early development.
No licensed real player database and no mandatory online mode.

## Alternatives
None cited as a repository; the README mentions Football Manager, Championship Manager and Bygfoot as inspirations.

## For you
Skip for data and AI, as it is a game, worth a look only if sports simulation amuses you.
