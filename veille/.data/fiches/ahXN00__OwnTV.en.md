# ahXN00/OwnTV

> **Native IPTV player** for Android TV, fed by your own sources.

## The problem
IPTV players for televisions are often awkward with a remote and slow with large lists.

## What it actually does
Plays Xtream, M3U and Stalker with two engines (libmpv and ExoPlayer), programme guide, catch-up, recording, four-channel mosaic, profiles, TMDB metadata. The core lives in a separate library, OwnTV_Core.

## How it is wired
```mermaid
flowchart TD
  G["gradle/libs.versions.toml"] --> B["app/build.gradle.kts"]
  B --> A["app/src - Kotlin Compose"]
  BP["baselineprofile"] --> A
  TI["tools/i18n"] --> A
  X["extras/worker"] --> A
```

## Trying it
```bash
git clone https://github.com/ahXN00/OwnTV.git
./gradlew assembleDebug
```

## Cost and gotchas
Free, but you need a subscription or a list of your own; OpenSubtitles requires an account with quotas. Android 8 minimum.

## What it is not
It is not a channel provider, and it is not meant for phones. Respecting the rights on the streams you add is your responsibility.

## Alternatives
None compared; the project only cites its companion repositories OwnTV Mobile and OwnTV Core.

## For you
Skip: a living-room app of no interest for data or AI work.
