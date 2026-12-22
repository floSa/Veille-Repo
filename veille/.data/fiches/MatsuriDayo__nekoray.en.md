# MatsuriDayo/nekoray

> **Qt interface** for managing proxies on Windows and Linux, with sing-box as the engine.

## The problem
Configuring sing-box by hand in JSON is tedious.
Managing several profiles and subscriptions is even more so.

## What it actually does
The Qt interface edits profiles (SOCKS, Shadowsocks, VMess, VLESS, Trojan, TUIC, etc.) and imports subscriptions.
`ConfigBuilder.cpp` generates the configuration, sent over gRPC to the Go core `nekobox_core` which drives sing-box.

## How it is wired
```mermaid
flowchart TD
  MW["ui/mainwindow.cpp"] --> ED["dialog_edit_profile.cpp"]
  ED --> DB["db/Database.cpp"]
  SUB["sub/GroupUpdater.cpp"] --> FMT["fmt/Link2Bean.cpp"]
  FMT --> DB
  DB --> CB["db/ConfigBuilder.cpp"]
  MW --> GRPC["rpc/gRPC.cpp"]
  GRPC --> CORE["nekobox_core/core_box.go"]
```

## Trying it
```bash
scoop install nekoray
```

## Cost and gotchas
Free. On Windows, the Microsoft C++ runtime may be missing. Archived repository: no security fixes to expect for a tool that carries your traffic.

## What it is not
It is not a VPN service: no server is provided.
The repository will no longer be maintained.

## Alternatives
None named as an alternative in the README.

## For you
Skip it: archived and unrelated to data or MLOps.
