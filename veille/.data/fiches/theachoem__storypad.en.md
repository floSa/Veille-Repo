# theachoem/storypad

> Mobile private **diary** keeping data on the device, for people who journal.

## The problem
Journal applications often centralize private writing with a publisher.

## What it actually does
Chronological feed with rich text, photos, moods, tags and search.
Passcode or biometric lock, private Google Drive sync and local export.
Flutter in MVVM with Provider and an ObjectBox database; Pro options as a one-time purchase.

## How it is wired
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> VIEWS["lib/views"]
  VIEWS --> PROV["lib/providers"]
  PROV --> CORE["lib/core"]
  VIEWS --> EDIT["packages/storypad_editor"]
  VIEWS --> WID["lib/widgets"]
  TRAD["translations"] --> VIEWS
```

## Trying it
```sh
bin/dev --community
bin/dev --community-ios
bin/dev --community-macos
```

## Cost and gotchas
Free base version, StoryPad Pro paid once. Building requires Flutter 3.29.0, Java 21 for Android and Ruby 3.3.5 for iOS.

## What it is not
Not a collaborative note-taking tool.
The privacy statement says nothing about backup encryption.

## Alternatives
Not documented in the README.

## For you
Skip it for your job; it can only serve as an example of MVVM structure in Flutter if you have to do mobile work.
