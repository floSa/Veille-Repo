# luckjiawei/frpc-desktop

> **Cross-platform graphical client for frp**, which configures tunnels without editing files.

## The problem
Exposing a service behind a NAT with frp requires writing and maintaining configuration files by hand.

## What it actually does
Vue interface on a Rust (Tauri) backend that launches the frpc and cloudflared processes.
Downloads the desired frpc version, with optional mirrors.
Tunnels and settings stored in SQLite; `frpc.toml` import, auto-start.
TCP, UDP, STCP and XTCP proxies.

## How it is wired
```mermaid
flowchart TD
  VIEW["src/views/tunnel/index.vue"] --> STORE["src/store/tunnel.ts"]
  STORE --> IPC["src/core/IpcRouter.ts"]
  IPC --> CMD["commands/mod.rs"]
  CMD --> PROC["process/mod.rs"]
  PROC --> FRPC["providers/frpc.rs"]
  PROC --> CF["providers/cloudflared.rs"]
  CMD --> DB["db/tunnel_repo.rs"]
```

## Trying it
```bash
npm ci
npm run tauri:dev
npm run tauri:build
```
Development commands; Node.js 22.12+ and stable Rust are required.

## Cost and gotchas
Free (MIT), but a reachable frps server is needed. On macOS, the application may be flagged as damaged (`sudo xattr -cr Frpc-Desktop.app`).

## What it is not
It is not the tunnel server: only the client side is handled.
Opening a service to the Internet remains a risk you must assess yourself.

## Alternatives
- Podux: web interface by the same author, to manage frpc from a browser.

## For you
Skip it: a convenience networking tool, with no specific contribution to data or MLOps work.
