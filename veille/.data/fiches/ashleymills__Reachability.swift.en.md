# ashleymills/Reachability.swift

> **Swift library that reports network connectivity changes on Apple platforms.**

## The problem
An Apple app needs to know whether it is on Wi-Fi, cellular or offline, and Apple's sample is awkward to use in Swift.

## What it actually does
Rewrites Apple's Reachability sample in Swift.
Notifies via closures or via `NotificationCenter`, on the main queue.
Covers iOS, macOS and tvOS; all the logic fits in a single file.

## How it is wired
```mermaid
flowchart TD
  spm["Package.swift"] --> reach["Reachability.swift"]
  pod["ReachabilitySwift.podspec"] --> reach
  priv["PrivacyInfo.xcprivacy"] --> reach
  ios["ReachabilitySample iOS"] --> reach
  tst["ReachabilityTests.swift"] --> reach
```

## Trying it
```bash
brew update
brew install carthage
carthage update
```
Other routes: `pod 'ReachabilitySwift'` with CocoaPods, Swift Package Manager, or copying the file.

## Cost and gotchas
Free under MIT.
The announced compatibility stops at iOS 12, macOS 10.14 and tvOS 12; the last push dates from October 2024.

## What it is not
Not a network client nor an application-level reachability test: it tracks the state of the connection.

## Alternatives
tonymillion/Reachability: the project this one is inspired by.

## For you
Skip: only useful to an Apple app, unrelated to data or AI work.
