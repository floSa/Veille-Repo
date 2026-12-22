# oldj/SwitchHosts

> **Desktop application** for managing and switching hosts files, aimed at developers.

## The problem
Editing the hosts file by hand requires elevated rights and leads to oversights.

## What it actually does
Manages system, local and remote hosts entries, groups and folders.
Switches from the window or the notification area, with trash and import-export.
The Rust backend writes the file with elevation; a local HTTP API is available.

## How it is wired
```mermaid
flowchart TD
  UI["pages/index.tsx"] --> A["agent.ts"]
  A --> C["commands.rs"]
  C --> S["storage manifest.rs"]
  C --> H["hosts_apply write.rs"]
  H --> E["elevation.rs"]
  HT["http_api"] --> C
```

## Trying it
```powershell
choco install switchhosts
```
```bash
npm run tauri:dev
npm run tauri:build
```

## Cost and gotchas
Administrator rights to write the system file.
The built-in export includes neither preferences nor history: copy `~/.SwitchHosts` to save everything.

## What it is not
Not a DNS server or a proxy.
It only changes resolution on the local machine.

## Alternatives
No alternative named in the README.

## For you
Watch: handy if you juggle test environments, useless with managed DNS.
