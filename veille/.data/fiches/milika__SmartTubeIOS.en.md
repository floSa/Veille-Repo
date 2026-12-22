# milika/SmartTubeIOS

> **Native ad-free YouTube client for iPhone, iPad, Mac and Apple TV.**

## The problem
The YouTube app forces ads and sponsored segments on you.
The original SmartTube client only exists on Android.

## What it actually does
Playback up to 8K, SponsorBlock, DeArrow titles, Google sign-in, local subscriptions, downloads and iCloud sync.
A Swift package holds the InnerTube API and the views, an Xcode project holds the targets.

## How it is wired
```mermaid
flowchart TD
  ITA["InnerTubeAPI.swift"] --> SVC["Services"]
  SB["SponsorBlockService.swift"] --> VM["PlaybackViewModel"]
  SVC --> VM
  VM --> VIEWS["Views"]
  ENT["AppEntry.swift"] --> VIEWS
  SHARE["ShareExtension"] --> ENT
```

## Trying it
```bash
git clone https://github.com/milika/SmartTubeIOS
cd SmartTubeIOS
open SmartTube.xcworkspace
```

## Cost and gotchas
An Apple team identifier and a Firebase `GoogleService-Info.plist` file are required; Firebase is used for analytics and crashes.
Using an unofficial API may break and may go against YouTube's terms.

## What it is not
Not an official application, nor available turnkey on the App Store according to the README.

## Alternatives
None named in the README; SmartTube Android is cited as inspiration.

## For you
Ignore: entertainment on Apple hardware, with no data interest.
