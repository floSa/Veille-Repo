# leminlimez/Pocket-Poster

> **iOS app that installs custom wallpapers into PosterBoard.**

## The problem
iOS does not let you freely import animated wallpapers.
Installing them requires manipulations from a computer.

## What it actually does
SwiftUI views to browse wallpapers through the Cowabunga API and convert videos.
Writes the result into the PosterBoard template, relying on an exploit credited in the README.

## How it is wired
```mermaid
flowchart TD
  ROOT["RootView.swift"] --> CV["ContentView.swift"]
  CV --> NAV["Explore, Video, CarPlay"]
  COW["CowabungaAPI.swift"] --> DM["DownloadManager.swift"]
  DM --> PBM["PosterBoardManager.swift"]
  NAV --> VH["VideoHandler.swift"]
  VH --> RES["Resources/VideoCAML"]
  PBM --> RES
```

## Trying it
No documented command: retrieve the app identifier with Nugget from a computer.

## Cost and gotchas
A computer is still needed for the UUID.
The method relies on an exploit: an iOS update may close it.

## What it is not
Not a feature supported by Apple.
The README does not state the compatible iOS versions.

## Alternatives
leminlimez/Nugget: computer tool, already required for the setup step.

## For you
Skip it: iPhone customization, with no data use and dependent on an exploit.
