# xxf098/shadowsocksr-v2ray-trojan-android

> Android proxy client for ShadowsocksR, V2Ray and Trojan, for people who own a server.

## The problem
Using these protocols on Android requires a client that handles them together.

## What it actually does
It stores profiles and subscriptions, then routes traffic through a local VPN service.
The tun2socks layer in Go and native binaries carry the streams.
Subscriptions are updated by a dedicated task.

## How it is wired
```mermaid
flowchart TD
  act["Shadowsocks.scala"] --> db["database/"]
  sub["SubscriptionService.scala"] --> db
  act --> base["BaseService.scala"]
  base --> vpn["ShadowsocksVpnService.scala"]
  vpn --> v2["V2RayVpnThread.scala"]
  v2 --> t2s["tun2socks/"]
```

## Trying it
```bash
git submodule update --init
./build.sh
sbt clean android:package-release
```

## Cost and gotchas
You need a proxy server; building requires JDK 1.8, SBT 0.13, NDK r20b or r21e and a signing key, and fails on Windows.

## What it is not
Not a proxy or VPN provider.
Old build chain and no push since February 2024.

## Alternatives
None named in the README.

## For you
Skip it: an aging Android network client, unrelated to data or MLOps.
