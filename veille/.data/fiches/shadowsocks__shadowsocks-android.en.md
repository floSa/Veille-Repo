# shadowsocks/shadowsocks-android

> **Android client** for the Shadowsocks encrypted proxy protocol, for mobile, TV and Chrome OS.

## The problem
Routing an Android device's traffic through a Shadowsocks server requires a dedicated client.

## What it actually does
Based on the code: a VPN or proxy service, a profile database and a plugin system.
Relies on shadowsocks-rust and native components.

## How it is wired
```mermaid
flowchart TD
  UI["MainActivity.kt"] --> B["BaseService.kt"]
  B --> V["VpnService.kt"]
  B --> P["ProfileManager.kt"]
  B --> PL["PluginManager.kt"]
  B --> PI["ProxyInstance.kt"]
  PI --> R["shadowsocks-rust"]
```

## Trying it
```bash
rustup target add armv7-linux-androideabi aarch64-linux-android i686-linux-android x86_64-linux-android
git submodule update --init --recursive
```

## Cost and gotchas
Building requires JDK 11+, the Android SDK and NDK, and Rust. You must supply a Shadowsocks server. Proxy use may be regulated by local law.

## What it is not
Not a VPN service: no server is provided. The README only documents the build.

## Alternatives
None named in the README.

## For you
Skip: a mobile network utility unrelated to data or MLOps.
