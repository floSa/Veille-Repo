# wgtunnel/android

> **Alternative Android client for WireGuard and AmneziaWG, with automatic tunnels.**

## The problem
The official WireGuard client does not activate tunnels on its own and lacks an advanced kill switch.

## What it actually does
Automatic activation based on the active network, handshake monitoring and split tunneling.
Lockdown mode that blocks traffic if the tunnel drops, and a local SOCKS5 or HTTP proxy.
Separate, encrypted DNS, IP change detection, control through intents (Tasker), Android TV support.

## How it is wired
```mermaid
flowchart TD
  APP["app/src"] --> NM["networkmonitor"]
  APP --> LC["logcatter"]
  APP --> PI["pinger"]
  APP --> SCH["app/schemas"]
  LV["gradle/libs.versions.toml"] --> APP
  FL["fastlane/Fastfile"] --> APP
```

## Trying it
```bash
git clone https://github.com/wgtunnel/android
cd android
./gradlew assembleDebug
```

## Cost and gotchas
You need your own WireGuard or AmneziaWG server.
The full build with the core repository requires JDK 21, the Android NDK and a C toolchain.

## What it is not
Not a VPN service: no server is provided. It is an independent client, not the official application.

## Alternatives
- Official WireGuard Android client: plainer, it inspired this one.

## For you
Useful if you reach a homelab or training resources over mobile VPN, with no direct professional reach.
