# oguzhnatly/flutter_carplay

> **Adds CarPlay and Android Auto screens to an existing Flutter application.**

## The problem
Car screens impose native templates that Flutter cannot display.
Writing them in Swift and Kotlin doubles the work.

## What it actually does
Templates are described in Dart, then passed through method channels to the Swift and Kotlin plugins.
Selections come back as callbacks.
The CarPlay (`CP`) and Android Auto (`AA`) trees are distinct.

## How it is wired
```mermaid
flowchart TD
  FC["flutter_carplay.dart"] --> CC["carplay_controller.dart"]
  FC --> AAC["android_auto_controller.dart"]
  CC --> SW["SwiftFlutterCarplayPlugin.swift"]
  AAC --> PL["FlutterAndroidAutoPlugin.kt"]
  PL --> SVC["AndroidAutoService.kt"]
  EX["example/lib/main.dart"] --> FC
```

## Trying it
```sh
flutter pub add flutter_carplay
```

## Cost and gotchas
Apple must approve the CarPlay entitlement; Google has its category and distribution requirements.
The Android service accepts all hosts: restrict it before publishing.

## What it is not
Not a rendering of Flutter widgets in the car, nor support for Android Automotive OS.

## Alternatives
None named in the README.

## For you
Skip: embedded mobile development, far from data.
