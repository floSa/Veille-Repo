# neutralinojs/neutralinojs

> **Desktop application framework in HTML and JavaScript with no bundled Chromium.**

## The problem
A small Electron application bundles Chromium and Node.
The weight far exceeds the need.

## What it actually does
Uses the system webview and an internal static server, with a WebSocket for native operations.
Targets: Linux, macOS, Windows, web and Chrome.
Extensible in any language through extension IPC or child processes.

## How it is wired
```mermaid
flowchart TD
  MAIN["main.cpp"] --> SET["settings.cpp"]
  MAIN --> SRV["neuserver.cpp"]
  MAIN --> EXT["extensions_loader.cpp"]
  SRV --> ROUT["router.cpp"]
  SRV --> AUTH["permission.cpp"]
  ROUT --> API["api"]
```

## Trying it
```bash
npm i -g @neutralinojs/neu
neu create hello-world
cd hello-world
neu run
neu build
```

## Cost and gotchas
Rendering varies with each system's webview.
Check the licence before distributing.

## What it is not
Not a complete replacement for Electron: no built-in Node runtime.
No mobile target cited.

## Alternatives
No repository named; the README compares with Electron, NW.js and Tauri.

## For you
Worth watching to give a local Python tool a lightweight interface, via an extension or a child process.
