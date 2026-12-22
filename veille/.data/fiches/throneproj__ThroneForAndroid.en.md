# throneproj/ThroneForAndroid

> **Android proxy client** based on sing-box, managing profiles, subscriptions and rules.

## The problem
Configuring several proxies and routing rules on a phone is tedious, especially to share with the desktop.

## What it actually does
Works as a VPN or proxy only, with rule-based routing profiles. Shares the core and data model of Throne desktop: profiles, links and `.thrbackup` backups move between the two.

## How it is wired
```mermaid
flowchart TD
  GR["app/build.gradle.kts"] --> SRC["app/src Kotlin"]
  SRC --> SCH["app/schemas"]
  BS["buildSrc"] --> GR
  REP["repositories.gradle.kts"] --> GR
  REL["release_assets.py"] --> GR
  DG["tools/diagnostics"] --> SRC
```

## Trying it
No command documented: install the APK from the releases and verify it with `SHA256SUMS`.

## Cost and gotchas
Free, but you need proxy servers or subscriptions. Versions 2.x do not install over 1.x and configurations are not migrated.

## What it is not
It is not a proxy provider. Shadowsocks and Clash are only partially supported.

## Alternatives
- MatsuriDayo/NekoBoxForAndroid: the client it draws inspiration from.
- SagerNet/sing-box: the engine alone.

## For you
Skip it: a personal networking tool, unrelated to data or MLOps.
