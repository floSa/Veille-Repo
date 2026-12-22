# shnulaa/FlutterIPTV

> **Flutter IPTV player for Windows, Android and Android TV, with playlists supplied by the user.**

## The problem
Playing your M3U playlists on a TV with a remote is awkward with a general-purpose player.

## What it actually does
Imports M3U or TXT playlists by file, URL or QR code, displays the XMLTV EPG, manages favorites and history. Playback through `media_kit`, or ExoPlayer on Android TV. Four-way split screen and DLNA reception.

## How it is wired
```mermaid
flowchart TD
  AND["android/app"] --> MAIN["lib/main.dart"]
  WIN["windows/runner"] --> MAIN
  MPV["windows/cmake/libmpv.cmake"] --> WIN
  MAIN --> FEAT["lib/features"]
  FEAT --> CORE["lib/core"]
  TEST["test/"] --> CORE
```

## Trying it
```bash
git clone https://github.com/shnulaa/FlutterIPTV.git
cd FlutterIPTV
flutter pub get
flutter run -d windows
```

## Cost and gotchas
Building requires Flutter 3.5+, plus Android Studio or Visual Studio. The README states MIT, but the catalog records no license.

## What it is not
No channel or playlist is provided. The legality of sources is your responsibility. Interface and documentation mostly in Chinese.

## Alternatives
None named in the README.

## For you
Skip, since it is a consumer media player unrelated to data or MLOps.
