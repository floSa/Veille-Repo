# tauri-apps/tauri

> **Framework for desktop and mobile applications** with a web interface and a Rust core.

## The problem
Web applications packaged with a full browser are heavy to distribute.

## What it actually does
The web interface is displayed in the system webview (WebView2, WKWebView, WebKitGTK) instead of an embedded browser.
A Rust binary exposes commands and events to the front end.
It provides packaging, auto-update, system tray icon and notifications.

## How it is wired
```mermaid
flowchart TD
  web["HTML/CSS/JS"] --> ipc["ipc.js"]
  ipc --> cmd["command.rs"]
  cmd --> runtime["lib.rs"]
  runtime --> plugins["plugin.rs"]
  runtime --> webview["WRY WebView"]
  bundler["tauri-bundler"] --> runtime
```

## Trying it
```bash
npm create tauri-app@latest
```

## Cost and gotchas
Free under Apache-2.0. System prerequisites, including the Rust toolchain, must be installed; rendering depends on each system's webview.

## What it is not
Not a UI framework in itself: you need a web front end. The backend is programmed in Rust, not Python.

## Alternatives
No alternative repository named in the README.

## For you
Worth considering to package a local AI tool as a lightweight app if Rust does not put you off; no direct data use.
