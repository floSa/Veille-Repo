# Yu9191/wloc

> **Modules for iOS proxy apps** replacing the network location returned by Apple on one's own device.

## The problem
iOS does not let you choose the location derived from WiFi and cell towers.
Simulating it requires intercepting and modifying the response of Apple's location service.

## What it actually does
A script intercepts the `/clls/wloc` response and replaces the coordinates in the protobuf.
A web page, served by a Cloudflare Worker, lets you choose the point or paste a map link, with GCJ-02 to WGS84 conversion.
The location is kept in the proxy app's storage.

## How it is wired
```mermaid
flowchart TD
  P[worker/src/page.js] --> I[worker/src/index.js]
  I --> A[worker/src/parse.js]
  P --> M[modules proxy Surge, Loon, QX, Stash]
  M --> S[wloc-settings.js]
  S --> W[wloc.js]
  W --> R[Réponse WLOC modifiée]
```

## Trying it
Subscribe to the module in the proxy app, then, to host your own page:
```bash
git clone https://github.com/Yu9191/wloc.git
cd wloc/worker
npm install
npx wrangler login
npm run deploy
```

## Cost and gotchas
Requires a compatible proxy app and trusting a MITM certificate, which exposes the intercepted traffic.
According to the README, unusable from iOS 27 beta 6 onwards, with failures reported on iOS 18 and 26. Cloudflare free quota: 100,000 requests per day.

## What it is not
Does not touch the hardware GPS, which iOS may prefer when the signal is good.
Not a standalone app, and not reliable on recent versions.

## Alternatives
No maintained alternative is offered in the README.

## For you
Skip: fragile mobile tinkering, with TLS interception, with no data, AI or MLOps use.
