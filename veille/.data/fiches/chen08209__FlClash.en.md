# chen08209/FlClash

> **A cross-platform proxy client based on mihomo (Clash.Meta), for desktop and Android.**

## The problem
Configuring a proxy core by hand requires editing rule files.
Following connections and DNS requests without an interface is painful.

## What it actually does
It imports profiles from a subscription link or a file, with an editor, scripts and custom rules.
It offers system proxy, TUN mode, latency tests and live views of connections, requests and logs.
Backup goes through WebDAV or a local file, and Android accepts automation actions.

## How it is wired
```mermaid
flowchart TD
  UI["lib/ (Flutter)"] --> FFI["clash_ffi.dart"]
  FFI --> BR["core/dart-bridge"]
  BR --> GO["core/ (Go)"]
  UI --> PROXY["plugins/proxy"]
  UI --> HELP["services/helper (Rust)"]
  UI --> DAV["WebDAV"]
```

## Trying it
```bash
brew tap chen08209/tap
brew install --cask flclash
```

## Cost and gotchas
Free, but you must supply your own proxy server or subscription.
Building requires Flutter, Go and Rust, plus each platform's tools.

## What it is not
It is not a turnkey VPN: no server is provided.
Using a proxy may be regulated by law or by your network's policy.

## Alternatives
No alternative client named in the README.

## For you
Skip: a personal networking tool, unrelated to data or MLOps, and to be avoided on a work machine without approval.
