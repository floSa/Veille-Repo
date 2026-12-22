# N3urda/hongguoTV

> **Unofficial Android TV client** for Hongguo mini-series, in Chinese.

## The problem
Watching these mini-series on a television with a remote control calls for a suitable interface.

## What it actually does
Search, rankings, QR code login, account favorites and history.
Player with speed, quality, rotation, comments and bullet comments.
Built-in update that checks version, hash and signature.

## How it is wired
```mermaid
flowchart TD
  M["MainActivity.kt"] --> H["HomeFeedScreen.kt"]
  H --> C["ContentRepository.kt"]
  C --> S["Signer.kt"]
  P["PlaybackSources.kt"] --> R["PlaybackRoutes.kt"]
  P --> F["FfmpegAudioDecoder.java"]
  F --> J["ffmpeg_jni.cc"]
  M --> U["AppUpdater.kt"]
```

## Trying it
```bash
./kotlin-tv/gradlew -p kotlin-tv :core:test :app:testDebugUnitTest :app:lintDebug :app:assembleDebug
./scripts/build-kotlin.sh
```

## Cost and gotchas
Free. A third party's interface can change or block at any time, and the account can be restricted. Android 5.0 minimum, without validation on all televisions.

## What it is not
Not an official or affiliated client. The GPL license covers the code, not the content. The old `android/`, `ios/`, `src/` and `server/` folders are not used by the APK.

## Alternatives
No alternative repository named in the README.

## For you
Skip it: an entertainment app tied to an unofficial service, with a legal risk and no data use.
