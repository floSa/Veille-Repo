# Schlaubischlump/LocationSimulator

> macOS application that simulates the location of Apple devices, to test location-based apps.

## The problem
Testing a location-dependent application forces you to actually move around.

## What it actually does
It sets the position of a device or the iOS simulator by a long press on a map, without jailbreak.
It simulates walking, cycling or driving and navigation to a point.
It works over USB or Wi-Fi.

## How it is wired
```mermaid
flowchart TD
  ad["AppDelegate.swift"] --> app["Application.swift"]
  app --> vc["ViewController"]
  vc --> vw["Views"]
  vc --> ds["DeviceStatus.swift"]
  br["LocationSimulator-Bridging-Header.h"] --> ds
```

## Trying it
```bash
brew install --cask locationsimulator
```

## Cost and gotchas
Free; you need the DeveloperDiskImage files for your iOS version, and developer mode from iOS 16.

## What it is not
iOS 17 and later versions are not supported by this code.
Not a game cheating tool, a use the author does not support.

## Alternatives
- LocationSimulator by Watanabe Toshinori: the original inspiration, without a licence at the time.
- LocationSimulator2: successor in beta, closed source.

## For you
Skip: a mobile testing tool limited to old iOS versions, unrelated to data.
