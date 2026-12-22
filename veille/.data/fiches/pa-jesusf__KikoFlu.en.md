# pa-jesusf/KikoFlu

> **Cross-platform audio player** for doujin works, connected to a Kikoeru server.

## The problem
Listening to your hosted collection requires a not very comfortable web interface, with no background playback or floating subtitles.

## What it actually does
Flutter client with caching, downloads, background playback, subtitles in many formats with live translation, floating subtitles, tag search and multiple accounts.

## How it is wired
```mermaid
flowchart TD
  PUB["pubspec.yaml"] --> MN["lib/main.dart"]
  MN --> LS["lib/src"]
  L10["lib/l10n"] --> LS
  JAM["just_audio_media_kit"] --> LS
  LS --> AND["android"]
  LS --> IOS["ios"]
  TST["test"] --> LS
```

## Trying it
```bash
git clone https://github.com/pa-jesusf/KikoFlu.git
cd KikoFlu
flutter pub get
flutter build linux --release
```

## Cost and gotchas
Free. You need a Kikoeru server or the asmr.one service. Flutter 3.44.1 or later; the iOS IPA is not signed.

## What it is not
It is neither the server nor a content source. Translation in LLM mode depends on a service whose cost is not detailed.

## Alternatives
- Kikoeru: the self-hosted server it connects to, not a substitute.

## For you
Skip: a niche player for an audio catalogue, unrelated to data or ML.
