# 0xCUB3/wBlock

> A free and open-source ad blocker for Safari, for users of Mac, iPhone, iPad and Vision Pro.

## The problem
Safari imposes rule caps and a native format on blockers.
Without a suitable tool, ads, trackers and cookie banners stay visible.

## What it actually does
It compiles AdGuard-format lists into Safari rules spread across five blockers, up to 750,000 rules.
A separate extension runs scriptlets, userscripts and stylesheets.
It updates the lists, strips tracking parameters and syncs settings via iCloud.
Filtering is configured site by site.

## How it is wired
```mermaid
flowchart TD
  eng["wblock-engine"] --> core["wBlockCoreService"]
  upd["FilterUpdateAgent"] --> core
  core --> app["wBlock SwiftUI"]
  core --> ads["wBlock Ads"]
  core --> priv["wBlock Privacy et Security"]
  ext["extension-src"] --> scr["wBlock Scripts"]
  core --> scr
```

## Trying it
```bash
brew install --cask wblock
```

## Cost and gotchas
Free; on iPhone, iPad and Vision Pro, only the App Store version exists.
Private browsing requires allowing each extension by hand.

## What it is not
Not a multi-browser blocker: it targets Safari only.
It should not be stacked with another blocker, and Twitch ad blocking may temporarily stop working.

## Alternatives
No alternative described in detail: the README mentions uBlock Origin Lite, Wipr and AdGuard without repository links.

## For you
Skip it for your data and AI work: it is a browsing comfort tool on Apple, with no building block reusable in a pipeline.
