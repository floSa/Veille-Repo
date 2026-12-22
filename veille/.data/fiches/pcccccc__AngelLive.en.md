# pcccccc/AngelLive

> **Live stream player** for iOS, macOS and tvOS, for a Chinese-speaking audience.

## The problem
Following live broadcasts on Apple devices otherwise requires juggling applications, particularly on Apple TV.

## What it actually does
Three SwiftUI applications share a common core, `AngelLiveCore`, with a Top Shelf extension for tvOS. Playback relies on KSPlayer (LGPL branch) or VLCKit, your choice, with scrolling comments. The project is adapted from dart_simple_live. The source platforms are not detailed in the README.

## How it is wired
```mermaid
flowchart TD
  A["AngelLiveDependencies"] --> B["AngelLiveCore"]
  B --> C["iOS/AngelLive"]
  B --> D["TV/AngelLiveTVOS"]
  B --> E["macOS/AngelLiveMacOS"]
  D --> F["TopShelfExtension"]
  G["AngelLiveUITests"] --> C
```

## Trying it
```bash
git clone https://github.com/pcccccc/AngelLive.git
cd AngelLive
```
Then open `AngelLive.xcworkspace` in Xcode.

## Cost and gotchas
Xcode and iOS 17, macOS 15 or tvOS 17. KSPlayer and VLCKit (`USE_VLC=1`) are mutually exclusive because of FFmpeg symbols. The Bugsnag key is optional.

## What it is not
Not a streaming server nor a stream analysis tool. Documentation in Chinese, sponsored by an API reseller.

## Alternatives
None cited in the README.

## For you
Skip: a consumer player for Apple platforms, with no reusable component on the data side.
