# sk2andy/candy-browser

> Gesture-based **Android browser**, with Firefox extensions and self-hosted encrypted tab sync.

## The problem
Mobile browsers limit extensions and sync tabs through a vendor's cloud.

## What it actually does
Uses GeckoView (Mozilla-signed extensions, uBlock Origin) or Android System WebView, your choice.
The logic and the Compose interface are shared in Kotlin, with an iOS target on WKWebView.
Candy Sync end-to-end encrypts tabs (Argon2id, AES-256-GCM) through a Docker server you host.

## How it is wired
```mermaid
flowchart TD
  A1["app/src Android"] --> B1["shared/src"]
  A2["iosApp/CandyIos"] --> B1
  A1 --> A3["pocket-runtime/src"]
  A1 --> C2["sync/server"]
  C1["sync/extension"] --> C2
  C3["sync/protocol/openapi.yaml"] --> C2
```

## Trying it
```bash
cd sync/server
cp .env.example .env
docker compose pull candy-sync
docker compose up -d
```

## Cost and gotchas
Android 12 minimum. Sync requires your own server. The User CA variant lets an installed authority inspect all HTTPS traffic.

## What it is not
Not a desktop browser: only sync extensions exist for Chromium and Firefox. Stability fixes are announced. The licence has changed, with earlier versions under MPL.

## Alternatives
None named in the README.

## For you
Watch: the encrypted sync protocol is a neat example to read, unrelated to data.
