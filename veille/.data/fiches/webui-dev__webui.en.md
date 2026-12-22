# webui-dev/webui

> **C library** that uses an installed browser as a program's graphical interface.

## The problem
Classic GUI toolkits are heavy, and Electron bundles a whole browser.

## What it actually does
Serves pages with CivetWeb and talks to the browser over WebSocket, in a private profile.
The TypeScript bridge is converted to C by `js2c.js` and embedded in `webui.c`.
WebView is optional; wrappers exist for Python, Go, Rust, Zig and others.

## How it is wired
```mermaid
flowchart TD
  B1["bridge/webui.ts"] --> B2["js2c.js"]
  B2 --> B3["webui_bridge.h"]
  B3 --> L2["src/webui.c"]
  L1["include/webui.h"] --> L2
  L2 --> L3["civetweb.c"]
  L2 --> L4["win32_wv2.cpp"]
```

## Trying it
```sh
make
make WEBUI_USE_TLS=1
```

## Cost and gotchas
Free; you need a C compiler, and OpenSSL for TLS. The displayed version is a beta (2.5.0-beta.4).
The end user must have a browser.

## What it is not
Not a UI framework: HTML and CSS are still yours to write.
Several language wrappers are incomplete.

## Alternatives
No repository named; the README compares with Tauri, Qt, Electron and NW.js.

## For you
Worth following for dressing a Python or C++ tool in a lightweight interface, after first checking the maturity of the Python wrapper.
