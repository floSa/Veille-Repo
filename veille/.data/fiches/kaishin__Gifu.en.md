# kaishin/Gifu

> Swift library that animates GIFs in UIKit while limiting memory, for iOS developers.

## The problem
Animating large GIFs while keeping every frame in memory saturates the application.

## What it actually does
An `Animator` relies on a `FrameStore` that keeps only the current frame and the next ones.
The `GIFAnimatable` protocol adds animation to any `UIView` subclass.
The `GIFImageView` class covers the simple case.
It targets iOS, tvOS and visionOS.

## How it is wired
```mermaid
flowchart TD
  view["GIFImageView.swift"] --> prot["GIFAnimatable.swift"]
  prot --> anim["Animator.swift"]
  anim --> store["FrameStore.swift"]
  store --> frame["AnimatedFrame.swift"]
  store --> help["ImageSourceHelpers.swift"]
```

## Trying it
No shell command documented: add the Swift Package Manager dependency `https://github.com/kaishin/Gifu.git`, from 4.0.0.

## Cost and gotchas
Free; Swift 5.9 and Xcode 14 minimum, iOS 14 or tvOS 14.

## What it is not
Not a general image decoder nor a documented SwiftUI module.

## Alternatives
None named in the README.

## For you
Skip: an iOS interface component, outside any data or AI scope.
