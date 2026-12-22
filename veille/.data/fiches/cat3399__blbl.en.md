# cat3399/blbl

> **Unofficial Bilibili Android client for tablets, TVs and car stereos with remote control.**

## The problem
The official application is poorly suited to remote controls and old Android versions.
TV and car screens remain poorly served.

## What it actually does
Sidebar navigation: search, recommendations, categories, subscriptions, live, account.
Playback with Media3 or Ijkplayer, choice of resolution, codec, speed, subtitles and scrolling comments.
QR code login, from Android 5.

## How it is wired
```mermaid
flowchart TD
  main["MainActivity.kt"] --> video["VideoDetailActivity.kt"]
  video --> player["PlayerActivity.kt"]
  player --> danmaku["DanmakuEngine.kt"]
  video --> api["BiliApi.kt"]
  api --> net["BiliClient.kt"]
  player --> prefs["AppPrefs.kt"]
```

## Trying it
```bash
./gradlew assembleDebug
./gradlew assembleRelease
```

## Cost and gotchas
JDK 17 and Android SDK 36 to build.
An update through a hard-coded direct link is active during the test phase.

## What it is not
It is not a client authorized by Bilibili.
Without a license, reusing the code is not permitted; the author says they had Codex write it and copied another interface.

## Alternatives
The README cites BBLL and PiliPlus as inspirations, without comparing them.

## For you
Skip: an unofficial, unlicensed hobby client, nothing to reuse for a data / AI profile.
