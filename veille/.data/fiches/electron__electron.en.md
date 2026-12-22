# electron/electron

> **Desktop application framework** in JavaScript, HTML and CSS, built on Node.js and Chromium.

## The problem
Writing a native desktop application for each system is costly when you already master the web.

## What it actually does
A main process creates windows and accesses the system; renderer processes display the web UI.
The two communicate over IPC, with a context bridge to isolate APIs.
Prebuilt binaries install through npm; Visual Studio Code uses it.

## How it is wired
```mermaid
flowchart TD
  dev(("App developer")) --> browser["lib/browser/init.ts"]
  browser --> window["BrowserWindow"]
  window --> renderer["lib/renderer/init.ts"]
  renderer --> bridge["context-bridge.ts"]
  ipcm["ipc-main.ts"] <--> ipcr["ipc-renderer.ts"]
  browser --> ipcm
```

## Trying it
```bash
npm install electron --save-dev
```

## Cost and gotchas
Free under MIT. Each application bundles Chromium and Node: expect sizeable binaries and memory use.

## What it is not
Not a UI generator or a Python environment. The README covers neither packaging nor automatic updates.

## Alternatives
No alternative repository named in the README (electron/fiddle is a testing tool from the same project).

## For you
Worth knowing to understand the desktop AI applications built on it; you only need it if you have to ship an installable client.
