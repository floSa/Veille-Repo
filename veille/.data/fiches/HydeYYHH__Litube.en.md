# HydeYYHH/Litube

> **An unofficial YouTube client** for Android, ad-free and with downloads.

## The problem
The official app imposes ads and limits background and offline playback.

## What it actually does
Browses the feed, search, channels and Shorts in native Compose screens.
Plays in the background, downloads videos, subtitles and playlists, manages multiple accounts.
Builds on a fork of MediaServiceCore, with SponsorBlock and DeArrow.

## How it is wired
```mermaid
flowchart TD
  S["settings.gradle.kts"] --> B["app/build.gradle.kts"]
  V["libs.versions.toml"] --> B
  B --> A["app/src Compose"]
  P["proguard-rules.pro"] --> A
  F["fastlane/metadata"] --> A
```

## Trying it
```sh
git clone --branch v4 https://github.com/HydeYYHH/litube.git
cd litube
./gradlew :app:assembleDebug
```

## Cost and gotchas
Android 7.0 minimum, JDK 21 to build. An unofficial client may violate YouTube's terms; be careful with a signed-in account.

## What it is not
Not affiliated with Google. Stream extraction may break when YouTube changes.

## Alternatives
- SmartTube: uses the same original engine.
- NewTube: source of inspiration.

## For you
Skip it: leisure use with a risk to your account, with no professional value.
