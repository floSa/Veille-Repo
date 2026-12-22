# Ebullioscopic/Atoll

> **macOS app** that turns the MacBook notch into a surface for information and controls.

## The problem
The notch takes up screen space without contributing anything.

## What it actually does
Shows media, live activities, timers and system indicators around the notch.
Extensions can publish to it via Swift, JSON-RPC or JavaScript.
Built from boring.notch.

## How it is wired
```mermaid
flowchart TD
  entry["DynamicIslandApp.swift"] --> view["ContentView.swift"]
  view --> comp["components"]
  comp --> man["managers"]
  man --> media["mediaremote-adapter"]
  media --> fw["MediaRemoteAdapter"]
  upd["Updates appcast"] --> entry
```

## Trying it
```bash
git clone https://github.com/Ebullioscopic/Atoll.git && cd Atoll
open DynamicIsland.xcodeproj
```

## Cost and gotchas
macOS 14.6 or later, system permissions to grant. Building requires Xcode 16.

## What it is not
It is not a development tool.
Designed for notched MacBooks, even though external displays are supported.

## Alternatives
boring.notch: base project, cited in the credits.

## For you
Skip it: interface comfort on Mac, of no data or AI benefit.
