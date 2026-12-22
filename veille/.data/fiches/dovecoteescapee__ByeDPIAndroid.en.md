# dovecoteescapee/ByeDPIAndroid

> **Android application** that bypasses deep packet inspection and censorship through a local VPN.

## The problem
Some providers or states block sites through deep packet inspection.

## What it actually does
Runs the ByeDPI SOCKS5 proxy on the device and redirects all traffic to it through Android's VPN mode, with no remote server or root. Can also run in proxy mode, for example with AdGuard.

## How it is wired
```mermaid
flowchart TD
  gradle["build.gradle.kts"] --> app["app/build.gradle.kts"]
  app --> src["app/src/"]
  subm[".gitmodules"] --> src
  app --> pro["app/proguard-rules.pro"]
  meta["fastlane/metadata/"] --> readme["README.md"]
```

## Trying it
```bash
git clone --recurse-submodules
./gradlew assembleRelease
```

## Cost and gotchas
Free. Settings depend on the blocking you are targeting; building requires JDK, SDK, NDK and CMake.

## What it is not
Not a VPN: no encryption and no IP address masking. Last push in September 2024.

## Alternatives
None named in the README.

## For you
Skip it: a personal network utility, with no use in data or AI, and not very active.
