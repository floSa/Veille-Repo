# Varun7009/Obsidian-Music

> Android music player in Kotlin with FLAC decoding, synchronized lyrics and custom audio processing.

## The problem
Common Android players handle lossless FLAC, word-by-word lyrics and transitions between tracks poorly.

## What it actually does
Local and streaming playback with Media3 and native libFLAC, crossfade, automix, JadOO DSP. Synchronized lyrics, widgets, sleep timer, library and downloads stored in Room.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart LR
    U["UI Compose"] --> V["ViewModel Hilt"]
    V --> P["Media3 ExoPlayer"]
    P --> F["libFLAC natif"]
    V --> R["Room"]
    V --> N["OkHttp services externes"]
```

## Trying it
```bash
git clone https://github.com/Varun7009/Obsidian-Music.git
cd Obsidian-Music
./gradlew assembleDebug
./gradlew testDebugUnitTest
```

## Cost and gotchas
Requires JDK 17, the Android SDK, NDK 27 and CMake. APK distributed outside the Play Store. Streaming depends on external services that the README does not name.

## What it is not
Not affiliated with YouTube, Google or Spotify. Hosts no media.

## Alternatives
No alternative named in the README.

## For you
Ignore: an Android audio player unrelated to data, AI or MLOps.
