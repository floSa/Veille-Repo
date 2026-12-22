# zzanehip/The-OldOS-Project

> A SwiftUI recreation of the iOS interface from ten years ago, for the nostalgic and the curious.

## The problem
Getting the old iOS back requires an old iPhone.
And few examples show how to reproduce an entire system in SwiftUI.

## What it actually does
Imitates the home screen, the lock screen and the original apps.
Most of the apps use the phone's data (music, maps, web, weather).
The code is organised by app, with shared interface components.
Version 2.0 adapts it to recent devices, including iOS 26.

## How it is wired
```mermaid
flowchart TD
  XP["OldOS.xcodeproj"] --> AD["AppDelegate.swift"]
  AD --> AS["AppStore.swift"]
  AS --> AX["Assets et ecrans"]
  FL["fastlane"] --> XP
  TU["OldOSTests"] --> AS
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. Building goes through Xcode, so through a Mac.
No licence declared: "open source" in the text does not grant any right of reuse.

## What it is not
Not an operating system or an emulator: it is an app that imitates one.
Some of the apps are not finished.

## Alternatives
No alternative named in the README.

## For you
Skip: a mobile interface demo, without a licence and outside the data / AI field.
