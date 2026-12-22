# umr-xiaomai/kgka_Music_hl

> Unofficial **Flutter music client** for listening to Kugou and NetEase on several platforms.

## The problem
Official music services do not offer the same interface everywhere.
Bringing lyrics, playlists and cache together in one client requires a third-party tool.

## What it actually does
It searches, plays and downloads tracks through third-party APIs, in three quality levels.
It displays synchronised lyrics, including for local files, with online lookup if needed.
It imports QQ Music and NetEase playlists and keeps a 300 MB playback cache.

## How it is wired
```mermaid
flowchart TD
  PG["lib/ui/pages/player_page.dart"] --> PC["player_controller.dart"]
  PC --> AH["music_audio_handler.dart"]
  PC --> MA["music_api.dart"]
  MA --> API["lib/core/api_client.dart"]
  MA --> CS["cache_service.dart"]
  API --> CFG["lib/config/app_config.dart"]
  PC --> KT["LyricsOverlayService.kt"]
```

## Trying it
```bash
flutter pub get
flutter run
flutter test test/local_lyrics_test.dart
```

## Cost and gotchas
Flutter 3.11.5 or later. The default API is a third-party server, replaceable via `KA_MUSIC_API_BASE_URL`.
The README reserves the project for study and forbids commercial use, with no formal licence.

## What it is not
It is not a music service: it depends on unofficial APIs that may stop responding.
The right to play and download this content is not established.

## Alternatives
No alternative named in the README.

## For you
Skip: a consumer application, with no licence, dependent on third-party APIs whose legality nothing guarantees.
