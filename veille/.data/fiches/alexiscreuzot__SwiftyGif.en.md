# alexiscreuzot/SwiftyGif

> **GIF display engine** for iOS and macOS applications, aimed at Swift developers.

## The problem
Xcode asset catalogues do not recognise GIFs, and animating them consumes memory and CPU.

## What it actually does
`UIImage` and `UIImageView` extensions for loading local or remote GIFs.
Playback control, delegate for the lifecycle.
`levelOfIntegrity` and `memoryLimit` settings to trade off memory against CPU.

## How it is wired
```mermaid
flowchart TD
  UI["UIImage+SwiftyGif.swift"] --> UV["UIImageView+SwiftyGif.swift"]
  UV --> MG["SwiftyGifManager.swift"]
  NI["NSImageView+SwiftyGif.swift"] --> MG
  UI --> ER["SwiftyGifError.swift"]
  TS["SwiftyGifTests.swift"] --> UV
  PS["Package.swift"] --> UV
```

## Trying it
No shell command: installation goes through CocoaPods (`pod 'SwiftyGif'`), Carthage or Swift Package Manager.

## Cost and gotchas
Free, MIT. The performance measurements in the README date from an iPhone 6S and iOS 9.3.1: do not take them as current.

## What it is not
Not a native SwiftUI component: the README offers a `UIViewRepresentable` to copy.
No GIF editor or converter.

## Alternatives
No recommended alternative; the README compares its measurements with FLAnimatedImage, not listed as a repository.

## For you
Skip: a Swift UI building block, of no use for a data or MLOps profile.
