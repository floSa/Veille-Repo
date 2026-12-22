# pauljoda/Crest

> **Mac, iPhone and iPad browser** organised into isolated Spaces, each with its own accounts.

## The problem
A classic browser mixes logins, tabs and distractions in a single container.

## What it actually does
Each Space has its own cookies, history, credentials and settings.
On Mac, pages open in Chromium or WebKit; iPhone and iPad use WebKit.
It offers split view, preview, local translation and iCloud sync. The core is in C#, the interface in Swift.

## How it is wired
```mermaid
flowchart TD
  UI["BrowserPage.swift"] --> SP["Device.cs Espaces"]
  UI --> NAV["LoadAddress.cs"]
  NAV --> BR["CrestCore.swift"]
  BR --> EG["Engines.swift"]
  EG --> WK["WebKit ou Chromium"]
  SP --> ST["SessionState.cs"]
  ST --> SS["SessionStorage.cs"]
```

## Trying it
```bash
brew install --cask crest-browser
git clone https://github.com/pauljoda/Crest.git
cd Crest
Scripts/bootstrap.sh
open Crest.xcodeproj
```

## Cost and gotchas
Free, MPL-2.0. Apple silicon Mac on macOS 26.1 or iOS 26.1 at minimum.
Building requires Xcode, XcodeGen and a .NET SDK.

## What it is not
It is not a browser for Windows or Linux.
The locally built version ships only WebKit; extension compatibility varies.

## Alternatives
None named in the README.

## For you
Skip for work, as it is a personal browser reserved for very recent Apple systems.
