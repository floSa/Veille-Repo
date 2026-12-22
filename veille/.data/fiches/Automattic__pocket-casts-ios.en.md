# Automattic/pocket-casts-ios

> **Code** of the Pocket Casts podcast app for iPhone, Apple Watch and Apple TV.

## The problem
Listening to and syncing your podcasts across several Apple devices.

## What it actually does
Several Apple targets (iOS, Watch, TV, widgets, App Clip, intents) share a Swift package. Exportable database for debugging, server described in Protocol Buffers.

## How it is wired
```mermaid
flowchart TD
  I["podcasts iOS"] --> M["Modules/Sources"]
  W["Watch App"] --> M
  TV["TV App"] --> M
  WG["WidgetExtension"] --> M
  CI[".buildkite/pipeline.yml"] --> F["fastlane/Fastfile"]
  T["PocketCastsTests"] --> I
```

## Trying it
```bash
gem install bundler
make install_dependencies
bundle exec pod install
```

## Cost and gotchas
Mac and Xcode required; the server's protobuf files are not in this repository. The app's paid offering is not described here.

## What it is not
Neither the synchronization server nor the Android version.

## Alternatives
not documented

## For you
Skip it for data and AI: interesting only as an example of multi-target Swift architecture.
