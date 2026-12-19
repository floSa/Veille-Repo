# yashoncode/meetube

> Unofficial Android client for YouTube and YouTube Music, ad-free, with downloads and synced lyrics.

## The problem
The official YouTube app imposes ads, background playback limits and restricted downloads.

## What it actually does
Android client (APK) for videos and music: SponsorBlock, Return YouTube Dislike, downloads up to 4K, background playback, equalizer, Android Auto, a separate TV version. An "Ask about any video" option using your own Gemini key.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart LR
    A["App Android"] --> B["MediaServiceCore"]
    A --> C["SharedModules"]
    B --> Y["Services YouTube"]
    A --> S["SponsorBlock"]
    A --> G["Gemini clé perso"]
```

## Trying it
```
./gradlew :mobile:assembleStmobileDebug
./gradlew :mobile:assembleStmobileRelease
```

## Cost and gotchas
Free. Installed via APK outside the Play Store. Depends on YouTube's unofficial API, which can break and violates the terms of service. Submodules must be cloned (`--recurse-submodules`).

## What it is not
Not affiliated with YouTube or Google. The AI and lyrics features go through third-party services.

## Alternatives
SmartTube and NewTube are cited as the projects it draws inspiration from.

## For you
Ignore: an entertainment client unrelated to data, AI or MLOps.
