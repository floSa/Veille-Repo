# MatsuriDayo/NekoBoxForAndroid

> **Android proxy client** based on sing-box, for users who have their own servers.

## The problem
Configuring several proxy protocols on Android calls for a single interface.

## What it actually does
A Kotlin interface manages profiles and subscriptions and drives a VPN service.
The `libcore` engine, in Go on sing-box, routes the traffic.
A web dashboard is embedded.

## How it is wired
```mermaid
flowchart TD
  U["MainActivity"] --> A["ISagerNetService.aidl"]
  A --> P["ProxyService.kt"]
  D["Room database"] --> P
  S["SubscriptionUpdater.kt"] --> D
  P --> C["libcore (Go)"]
  V["VpnService.kt"] --> C
  C --> N["réseau"]
```

## Trying it
No documented command: download the APK from GitHub Releases.

## Cost and gotchas
The repository is archived. The Google Play version is controlled by a third party and is not free software: do not install it.
You need your own nodes or subscriptions.

## What it is not
Not a VPN provider: no server included.
No further maintenance expected on this repository.

## Alternatives
- SagerNet/SagerNet: the Android interface it borrows elements from.
- shadowsocks/shadowsocks-android: a more narrowly targeted client.

## For you
Skip it: an archived proxy client, risky to adopt and unrelated to data or AI.
