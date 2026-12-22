# Ebullioscopic/DynamicIsland

> **macOS app** (Atoll) turning the MacBook notch into an activity area.

## The problem
The MacBook notch takes up room without contributing anything.

## What it actually does
Shows media, live activities, timers and system indicators around the notch, with Swift and JavaScript extensions. Built on boring.notch.

## How it is wired
```mermaid
flowchart TD
  E["DynamicIslandApp.swift"] --> CV["ContentView.swift"]
  CV --> C["components"]
  C --> M["managers"]
  M --> H["helpers"]
  M --> R["mediaremote-adapter"]
  R --> F["MediaRemoteAdapter"]
```

## Trying it
```bash
git clone https://github.com/Ebullioscopic/Atoll.git && cd Atoll
open DynamicIsland.xcodeproj
```

## Cost and gotchas
macOS 14.6 or later, Xcode 16 to build. The app asks for system permissions.

## What it is not
Not an app for Linux or Windows, nor primarily for a Mac without a notch.

## Alternatives
- boring.notch: base project whose foundations Atoll reuses.

## For you
Skip: visual comfort on Mac, of no benefit to data or AI work.
