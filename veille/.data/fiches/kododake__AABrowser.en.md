# kododake/AABrowser

> **Web browser** for Android Auto screens, meant for passengers or a stationary vehicle.

## The problem
Android Auto offers no general-purpose browser. It is impossible to view a site or a video on the car screen while parked.

## What it actually does
Native Android application based on WebView: tabs, bookmarks, start page with six tiles, desktop or mobile mode, scaling, Widevine L3 protected video. No ad blocking.

## How it is wired
```mermaid
flowchart TD
  MA["MainActivity.kt"] --> TM["TabManager.kt"]
  MA --> UI["BrowserUIManager.kt"]
  MA --> PR["BrowserPreferences.kt"]
  TM --> WV["ConfiguredWebView.kt"]
  UI --> NAV["NavigationManager.kt"]
  NAV --> WV
  MA --> UM["UmamiTracker.kt"]
```

## Trying it
No documented command: install the APK from the releases or via Obtainium, then enable "Unknown sources" in the Android Auto developer settings.

## Cost and gotchas
Free, but Android 15 minimum. A self-hosted Umami instance receives the application opening and its version with a random identifier. Some sites imitate the project: use only this repository.

## What it is not
It is not a tool to use while driving: the author explicitly asks this. Nor is it a browser with an ad blocker.

## Alternatives
No real alternative compared; the author cites his other project AA Anything for projecting other applications.

## For you
Skip: a car gadget unrelated to data or ML, with a road safety concern.
