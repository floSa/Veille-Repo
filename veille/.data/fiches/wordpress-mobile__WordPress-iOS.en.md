# wordpress-mobile/WordPress-iOS

> Source code of the WordPress and Jetpack apps for iPhone, intended for contributors.

## The problem
Managing a WordPress site from a mobile browser is impractical. This repository lets you build and fix the dedicated app.

## What it actually does
It contains the app code, stats widgets and modular Swift packages. Tests cover the app and the modules. Buildkite and fastlane build, test and publish. Sign-in goes through OAuth on WordPress.com.

## How it is wired
```mermaid
flowchart TD
  SRC["Sources/Jetpack et Sources/WordPress"] --> WP["WordPress/Classes"]
  WP --> MS["Modules/Sources"]
  EXT["JetpackStatsWidgets"] --> MS
  T["Tests/KeystoneTests"] --> WP
  BK[".buildkite/pipeline.yml"] --> FL["fastlane/Fastfile"]
  FL --> SRC
```

## Trying it
```bash
rake dependencies
rake init:oss
rake xcode
```

## Cost and gotchas
Xcode and the repository's Ruby version are required, plus WordPress.com application credentials. Only the creator account can then sign in.

## What it is not
It is not a reusable library or the WordPress server. To simply use the app, compiling is pointless.

## Alternatives
None named in the README.

## For you
Skip: a mobile app unrelated to data, consult it only to study a large Swift project.
