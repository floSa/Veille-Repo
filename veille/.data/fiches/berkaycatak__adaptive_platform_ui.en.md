# berkaycatak/adaptive_platform_ui

> **Flutter widgets rendered as native iOS 26, Cupertino or Material depending on the platform.**

## The problem
A single Flutter interface looks foreign on recent iOS.

## What it actually does
Offers UIKit toolbars and tab bars with the Liquid Glass effect, buttons, menus, dialogs and fields.
Chooses the rendering according to the iOS version; Material 3 on Android.
Keeps a fixed toolbar above the navigator, with any router.

## How it is wired
```mermaid
flowchart TD
  ENT["adaptive_platform_ui.dart"] --> SRC["lib/src"]
  SRC --> IOS["ios Package.swift"]
  SRC --> AND["android/src"]
  EX["example/lib"] --> ENT
  TST["test"] --> SRC
```

## Trying it
No install command in the provided part of the README; you use `AdaptiveScaffold` and `AdaptiveApp` in Dart.

## Cost and gotchas
Targets iOS 15 minimum since version 1.0, with a migration to plan from 0.1.x.
Add the localization delegates, otherwise the pickers stay in English.

## What it is not
Not an application framework.
Some effects only exist on iOS 26 and later.

## Alternatives
No alternative repository named in the README.

## For you
Skip: Flutter mobile interface, with no link to data or models.
