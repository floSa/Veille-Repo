# KasemJaffer/receive_sharing_intent

> **Flutter plugin to receive texts, links and files shared by other applications.**

## The problem
Appearing in the Android and iOS share menu requires different native code on each platform.

## What it actually does
Passes shared content to Dart, on cold and warm start, as `SharedMediaFile` objects. Android SDK 21+ and iOS 13+, with Share Extension and built-in compose interface.

## How it is wired
```mermaid
flowchart TD
  EX["example/lib/main.dart"] --> API["receive_sharing_intent.dart"]
  API --> CH["receive_sharing_intent_mobile.dart"]
  CH --> MD["shared_media_file.dart"]
  CH --> KT["ReceiveSharingIntentPlugin.kt"]
  CH --> SW["ReceiveSharingIntentPlugin.swift"]
  VC["RSIShareViewController.swift"] --> SW
```

## Trying it
```bash
flutter config --enable-swift-package-manager
```
Then add `receive_sharing_intent` to `pubspec.yaml`.

## Cost and gotchas
Long iOS configuration (extension, App Groups, order of build phases). Swift Package distribution only, without CocoaPods. 266 open issues.

## What it is not
Sends nothing to other applications: it only receives. No desktop or web support.

## Alternatives
None cited in the README.

## For you
Skip unless you are developing a Flutter mobile application.
