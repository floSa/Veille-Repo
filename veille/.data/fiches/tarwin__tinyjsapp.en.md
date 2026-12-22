# tarwin/tinyjsapp

> **Builder of lightweight desktop applications**, with a txiki.js JavaScript backend and native webview.

## The problem
Electron ships a whole browser and produces heavy applications for small tools.

## What it actually does
It generates a project with a JavaScript backend (system access, SQLite) and an HTML frontend, linked by a Unix socket with no HTTP server.
The announced deliverable weighs about 6 MB, with menus, system tray, notifications and auto-update.
Vite templates (React, Vue, Svelte) and a skill for coding agents are provided.

## How it is wired
```mermaid
flowchart TD
  cli["cli.js"] --> tpl["template/src/backend/main.js"]
  fe["frontend/index.html"] --> bridge["runtime/bridge.js"]
  bridge --> tiny["runtime/tiny.js"]
  tpl --> tiny
  tiny --> lin["launcher-linux.cc"]
  tiny --> mac["launcher-macos.cc"]
  tiny --> win["launcher-win.cc"]
```

## Trying it
```bash
curl -fsSL https://tinyjs.app/install | sh
tinyjs new myapp
cd myapp
tinyjs dev
```

## Cost and gotchas
Linux requires WebKitGTK 4.1, Windows the WebView2 runtime. AAC audio and Web Audio are problematic on Linux.
Project from July 2026; installation runs a downloaded script.

## What it is not
It is neither Node nor Chromium: rendering depends on the system webview, so it varies from one platform to another.

## Alternatives
- Electron: for identical rendering everywhere, at the cost of weight.

## For you
Worth testing to give a desktop interface to a small local data tool, as long as its youth does not bother you.
