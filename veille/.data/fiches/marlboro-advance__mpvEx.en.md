# marlboro-advance/mpvEx

> An **Android video player** built on libmpv, with a simplified interface, for mobile users.

## The problem
mpv-android is powerful but its interface remains austere.

## What it actually does
Derived from mpv-android with a Material 3 interface.
Background playback, picture-in-picture, external subtitles and audio tracks.
SMB, FTP and WebDAV shares, playlists and search.

## How it is wired
```mermaid
flowchart TD
  G["settings.gradle.kts"] --> A["app/build.gradle.kts"]
  L["libs.versions.toml"] --> A
  A --> SRC["app/src"]
  SRC --> DB["app/schemas : Room"]
  F["fastlane/metadata"] --> SRC
  W["website"] --> D["docs/index.html"]
```

## Trying it
No documented build command. Install from Google Play or the Releases.

## Cost and gotchas
Free and ad-free. Building requires JDK 17 and the Android SDK.

## What it is not
It is not a finished version: the project says it is in development with bugs to be expected.
Android only.

## Alternatives
- mpv-android: the original base, cited in the acknowledgements.
- mpvKt: another project cited in the acknowledgements.

## For you
Skip it, since it is a media player unrelated to data or MLOps.
