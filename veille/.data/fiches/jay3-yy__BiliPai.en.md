# jay3-yy/BiliPai

> **Unofficial Android client** for BiliBili in Kotlin and Jetpack Compose.

## The problem
Anyone who wants a different experience from the official BiliBili client, on phone or tablet, has none built in.

## What it actually does
DASH playback with danmaku, audio mode, anime and live, messages, offline cache.
Plugins (segment skipping, ad removal, image enhancement), DLNA and Cast streaming, WebDAV backup.

## How it is wired
```mermaid
flowchart TD
  main["MainActivity.kt"] --> play["PlaybackService.kt"]
  main --> plug["PluginManager.kt"]
  main --> db["AppDatabase.kt"]
  main --> set["SettingsManager.kt"]
  play --> dan["danmaku-engine"]
  set --> dav["WebDavBackupService.kt"]
```

## Trying it
```bash
git clone https://github.com/jay3-yy/BiliPai.git
cd BiliPai
./gradlew :app:assembleDev
```

## Cost and gotchas
Android 8.0 or later; build with JDK 21 and a GitHub Packages token. Some quality levels require a BiliBili account.

## What it is not
Not affiliated with BiliBili, and dependent on its APIs. Usage statistics are managed in the settings.
The television version is announced for later.

## Alternatives
PiliPlus: cited by the README as a reference for playback and mobile experience.

## For you
Skip: entertainment client for a Chinese platform, unrelated to data or AI.
