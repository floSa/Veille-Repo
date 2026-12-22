# clash-verge-rev/clash-verge-rev

> **Desktop interface** for the Clash Meta (mihomo) proxy core, on Windows, Linux and macOS.

## The problem
Configuring a proxy core with files and the command line is tedious and error-prone.

## What it actually does
Tauri application that bundles mihomo, manages profiles and rules, offers system proxy and TUN mode.
It lets you edit nodes and rules, enrich the configuration by merge or script, and back up via WebDAV.
The front end calls native Rust commands that drive the core's lifecycle.

## How it is wired
```mermaid
flowchart TD
  user(("Desktop user")) --> main["main.tsx"]
  main --> cmds["cmds.ts"]
  cmds --> native["Native commands"]
  native --> manager["core/manager/mod.rs"]
  manager --> config["config.rs"]
  config --> profiles[("profiles.rs")]
```

## Trying it
```bash
pnpm i
pnpm run prebuild
pnpm dev
```
For everyday use, download the package from the Release page.

## Cost and gotchas
The application is free but you need your own proxy servers or subscription. The README carries advertisements for paid providers, not to be taken as a technical recommendation.

## What it is not
It is not a VPN service: no server is provided. The code is under GPL-3.0, and development requires the Tauri prerequisites.

## Alternatives
No alternative repository named in the README.

## For you
Unrelated to data or MLOps: it is a personal networking client, to consider only if you already need a proxy.
