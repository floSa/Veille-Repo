# liuchuancong/pure_live_TV

> **Android TV player** that aggregates many live streaming platforms, controllable with the remote.

## The problem
Watching live streams from several sites on a television means switching apps.

## What it actually does
About thirty platforms and M3U IPTV sources, with search, favourites, scrolling comments and several playback engines. A phone serves as a remote via QR code. Backup and synchronisation over the local network.

## How it is wired
```mermaid
flowchart TD
  MN["lib/main.dart"] --> CO["lib/core"]
  CO --> MD["lib/modules"]
  MD --> SV["lib/services"]
  SV --> PL["lib/platforms"]
  SV --> WB["web_remote/src"]
  MN --> AN["android/app"]
```

## Trying it
```bash
flutter pub get
flutter build apk --release --flavor impeller --split-per-abi \
  --target-platform android-arm,android-arm64,android-x64
```

## Cost and gotchas
Android 7.0 or later. Bilibili high definition requires signing in. The README states GPL-3.0 whereas the catalogue says AGPL-3.0.

## What it is not
Not a subscription bypass service, according to the README. Content remains the property of the platforms.

## Alternatives
pure_live, the mobile version it derives from; dart_simple_live, cited as a reference.

## For you
Skip it: an entertainment app unrelated to data or AI.
