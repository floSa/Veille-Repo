# immaghzbad/AetherST

> **VPN and proxy client** for Android and Windows to connect from censored networks.

## The problem
On filtered networks, packet inspection blocks classic VPNs.

## What it actually does
Offers the MASQUE (HTTP/3 and HTTP/2), WireGuard, nested WireGuard and Cloudflare Zero Trust transports.
Can add a second Psiphon or Tor layer, with gateway scanning and real-time logs.

## How it is wired
```mermaid
flowchart TD
  root["build.gradle.kts"] --> appsrc["app/src"]
  root --> csrc["composeApp/src"]
  libs["app/libs (psiphontunnel)"] --> appsrc
  msi["composeApp/patch-msi.ps1"] --> csrc
  appsrc --> upd["update.json et updatewin.json"]
  csrc --> upd
```

## Trying it
```bash
./gradlew :app:assembleRelease
./gradlew :composeApp:run
```

## Cost and gotchas
Free; building requires JDK 17 and the Android NDK. Traffic goes through third-party networks (Cloudflare, Psiphon, Tor) and use may be regulated depending on the country.

## What it is not
Not a guarantee of anonymity, and no documented security audit.
The tunnel mode through Tor accepts only MASQUE over HTTP/2.

## Alternatives
- psiphon-tunnel-core: the underlying Psiphon engine, if only that route is useful.

## For you
Skip: it answers a network circumvention need, unrelated to your data projects, and the license still needs checking.
