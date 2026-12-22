# verback2308/Opaline

> **A native, ad-free YouTube client for devices on iOS 12 and later.**

## The problem
The official app no longer runs on old devices, and the browser caps out at low quality.

## What it actually does
Plays up to 1080p60 (2K/4K on AV1 hardware), Shorts, offline download, background audio, PiP, SponsorBlock and subtitles. Written in UIKit with no external dependency. A helper server solves YouTube's JavaScript challenges for some videos.

## How it is wired
```mermaid
flowchart TD
  APD["AppDelegate.swift"] --> MTB["MainTabBarController.swift"]
  MTB --> HVC["HomeViewController.swift"]
  HVC --> WVC["WatchViewController.swift"]
  HVC --> INN["InnertubeClient.swift"]
  WVC --> PFA["PlaybackFacade.swift"]
  PFA --> HLS["HLSGenerator.swift"]
  WVC --> DL["VideoDownloader.swift"]
```

## Trying it
```bash
git clone https://github.com/verback2308/Opaline.git
cd Opaline
cp Config/Local.xcconfig.example Config/Local.xcconfig
./make_ipa.sh
```

## Cost and gotchas
Installation by sideloading or a package repository on a jailbroken device. The helper server receives the video ID; its code is not yet published. Without it, dubs and children's videos are unavailable.

## What it is not
Not affiliated with YouTube or Google. Comments are read-only. Relies on an internal API that may change without notice.

## Alternatives
- Joeviocoe/Opaline: third-party port for iOS 9.3 on armv7, not maintained by the author.

## For you
Skip: consumer app for old Apple hardware, outside your field.
