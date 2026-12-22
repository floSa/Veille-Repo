# JohnCoates/Aerial

> **The old repository** of the macOS Aerial screen saver, with the Apple TV aerial views.

## The problem
The Apple TV aerial videos were not available as a screen saver on Mac. This repository brought them in `.saver` format.

## What it actually does
A screen saver in Swift with a small host app and a preferences panel. Translations come from `Resources/Community`, updates from `appcast.xml`. Version 4.0 was rewritten as an App Extension, now developed in another repository.

## How it is wired
```mermaid
flowchart TD
  XP["Aerial.xcodeproj"] --> AS["Aerial/Source"]
  XP --> AA["Aerial/App/AppDelegate.swift"]
  MU["Resources/MainUI"] --> AS
  CO["Resources/Community"] --> MU
  AA --> MU
  AC["appcast.xml"] --> AA
  TE["Tests/PreferencesTests.swift"] --> AS
```

## Trying it
No documented commands. The README points to the aerialscreensaver.github.io site and to the new repository.

## Cost and gotchas
Free, under MIT. macOS only. Installing from this repository means getting the old version.

## What it is not
It is no longer the active development repository: it is presented as historical. Nor is it version 4.0 as an App Extension.

## Alternatives
- AerialScreensaver/Aerial: the application's current repository, to be preferred.

## For you
Skip it, since it is an archive of a macOS comfort tool, unrelated to data or MLOps.
