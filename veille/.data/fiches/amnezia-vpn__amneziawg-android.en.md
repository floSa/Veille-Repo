# amnezia-vpn/amneziawg-android

> Android app that controls AmneziaWG VPN tunnels, for users of this protocol.

## The problem
Using AmneziaWG on Android requires a dedicated client. The command line is not practical on a phone.

## What it actually does
Provides a graphical interface (`ui` module) on top of a network engine (`tunnel` module).
The native code, fetched through git submodules, is compiled via `tunnel/tools`.
The README details no other feature.

## How it is wired
```mermaid
flowchart TD
  SET["settings.gradle.kts"] --> UIB["ui/build.gradle.kts"]
  SET --> TB["tunnel/build.gradle.kts"]
  UIB --> UISRC["ui/src"]
  UISRC --> TSRC["tunnel/src"]
  TB --> TSRC
  SUB[".gitmodules"] --> TOOLS["tunnel/tools CMakeLists.txt"]
  TOOLS --> TSRC
```

## Trying it
```bash
git clone --recurse-submodules https://github.com/amnezia-vpn/amneziawg-android
cd amneziawg-android
./gradlew assembleRelease
```

## Cost and gotchas
Available on the Play Store; you need an AmneziaWG server on the other side. On macOS, the build may ask for `flock(1)`.

## What it is not
It is neither a VPN provider nor the server. The documentation is limited to building.

## Alternatives
No alternative named in the README.

## For you
Skip: a mobile VPN client unrelated to data or AI.
