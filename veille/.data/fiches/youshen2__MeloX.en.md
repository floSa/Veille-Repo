# youshen2/MeloX

> Unofficial SwiftUI player for NetEase Cloud Music on iPhone, iPad, Mac and Apple Watch.

## The problem
The official client does not offer the native interface, animated lyrics or equalizer the author is looking for.

## What it actually does
Native client that calls the NetEase API directly: search, playlists, downloads, word-by-word lyrics, 10-band equalizer, automix via a Core ML model (BeatNet). The Apple Watch version is still in development.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart LR
    A["MeloX iOS"] --> N["Core/Networking"]
    D["MeloXDesktop Mac"] --> N
    W["MeloXWatch"] --> N
    N --> Y["API NetEase"]
    A --> P["Core/Playback AutoMix"]
```

## Trying it
```bash
git clone https://github.com/youshen2/MeloX.git MeloX
cd MeloX
open MeloX.xcodeproj
```

## Cost and gotchas
Xcode 27.1 and iOS 26 required; an Apple Developer account for a real device. Interfaces not guaranteed by NetEase. The PV lyrics module is under a non-commercial license, separate from the GPL.

## What it is not
Not a paywall or region bypass. Not affiliated with NetEase. The README asks you to delete the download within 24 hours, a wording to read with caution.

## Alternatives
No alternative named; YesPlayMusic is cited as a reference.

## For you
Ignore: an Apple music player tied to a Chinese service, unrelated to data or AI work.
