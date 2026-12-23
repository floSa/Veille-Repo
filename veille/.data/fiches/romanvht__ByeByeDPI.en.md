# romanvht/ByeByeDPI

> **Android app** that routes traffic through ByeDPI, locally, against DPI filtering.

## The problem
Some networks block or throttle sites by inspecting packets (DPI).
Without a remote server or a paid VPN, an Android phone has no simple countermeasure.

## What it actually does
The app runs ByeDPI on the phone and redirects traffic to it, in local VPN or proxy mode.
The C code is called through JNI: byedpi for desynchronization, hev-socks5-tunnel for the tunnel.
It offers automatic start, lists of command-line parameters, per-app tunneling, and import and export of settings.
Improved compatibility with Android TV and set-top boxes.

## How it is wired
```mermaid
flowchart TD
  A["activities/MainActivity.kt"] --> B["services/ServiceManager.kt"]
  B --> C["services/ByeDpiVpnService.kt"]
  B --> D["services/ByeDpiProxyService.kt"]
  C --> E["core/TProxyService.kt"]
  D --> F["core/ByeDpiProxy.kt"]
  E --> G["cpp/hev-jni.c"]
  F --> H["cpp/byedpi-jni.c"]
```

## Trying it
```bash
git clone --recurse-submodules
./gradlew assembleRelease
```
The clone command appears without a URL in the README.

## Cost and gotchas
Free; the default settings may require adjustments to be stable.
Building hev_socks5_tunnel fails on Windows: go through WSL. Check that the download comes from the official site byebyedpi.xyz.

## What it is not
Not a VPN: no remote server, no encryption, the IP address remains visible.
The legality of filtering circumvention depends on the country.

## Alternatives
- hufrea/byedpi: the engine alone, without an Android interface.
- dovecoteescapee/ByeDPIAndroid: the original implementation this one comes from.

## For you
Skip for a data or MLOps profile: a network utility for phones, unrelated to pipelines or models.
