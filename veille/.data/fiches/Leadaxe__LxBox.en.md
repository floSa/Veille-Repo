# Leadaxe/LxBox

> **Android VPN and proxy client** based on a fork of sing-box, with rule-based routing.

## The problem
Android allows only one active VPN: you cannot combine proxy, WARP and Tailscale with their applications.

## What it actually does
It runs more than twelve protocols in a single core and routes by application, domain or address.
It imports subscriptions, chains hops, balances load and logs connections.
The Flutter logic builds the configuration and passes it to the Android host.

## How it is wired
```mermaid
flowchart TD
  LIB["app/lib"] --> AND["app/android hôte VPN"]
  CONT["app/contract"] --> TEST["app/test"]
  TEST --> LIB
  SRV["public-servers-manifest.json"] --> LIB
  BUILD["scripts/build-local-apk.sh"] --> AND
```

## Trying it
No command in the README: download the APK from Releases, F-Droid or Google Play.

## Cost and gotchas
Free, with no account or telemetry according to the author. You still have to supply the servers, except for WARP.
The legality of use depends on the country.

## What it is not
It is not a VPN provider.
Its wealth of settings assumes you know the protocols.

## Alternatives
- SFA: sing-box's reference client, configured in raw JSON.
- Hiddify, NekoBox or Karing: rules limited to proxy, direct or block.

## For you
Skip for work, since it is a personal networking client unrelated to data.
