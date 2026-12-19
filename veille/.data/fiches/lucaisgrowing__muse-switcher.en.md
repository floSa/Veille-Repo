# lucaisgrowing/muse-switcher

> Native macOS, Windows and Android client for managing several Meta Muse accounts, with proxies and usage tracking.

## The problem
Muse (muse.ai) does not isolate several accounts in the same browser. Switching account, proxy or model provider for Muse Code is done by hand.

## What it actually does
Each account lives in a separate WebView container (cookies, localStorage, IndexedDB), with its own HTTP or SOCKS5 proxy. A local proxy (127.0.0.1:18421/v1) switches Muse Code's provider without writing a key in plain text. The tool tracks quota and tokens, offers a multi-account group chat and an encrypted `.musebackup` or WebDAV backup.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart LR
  A[Application native] --> B[Conteneurs par compte]
  A --> C[Proxy local 127.0.0.1:18421]
  C --> D[Fournisseurs OpenAI-compatibles]
  A --> E[Muse Relay PWA mobile]
  A --> F[Sauvegarde .musebackup / WebDAV]
```

## Trying it
```bash
npm install
npm run build:app   # macOS
npm run build:win   # Windows
npm run typecheck
npm test
```

## Cost and gotchas
Free, but you need a Muse account. The binaries are unsigned: Gatekeeper and SmartScreen warn on first launch. The build requires Swift 6 (macOS) or Rust (Windows), which are missing from the prerequisites list.

## What it is not
It is not an official Meta tool. It only serves the Muse ecosystem, unrelated to data or MLOps work. Bypassing quotas by rotating accounts may violate the service's terms of use (not documented in the README).

## Alternatives
No alternative named in the README.

## For you
Ignore: a convenience tool for a consumer product (Muse), unrelated to data / AI / MLOps work, by a single maintainer.
