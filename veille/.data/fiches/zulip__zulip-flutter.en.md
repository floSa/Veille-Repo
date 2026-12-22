# zulip/zulip-flutter

> **Official Zulip mobile app** for Android and iOS, written in Flutter.

## The problem
Following threaded team discussions on mobile requires a dedicated client.

## What it actually does
Connects to a Zulip server (9.0 or later), shows messages and unreads, lets you write and receives notifications.
In June 2025 it replaced the old React Native application.

## How it is wired
```mermaid
flowchart TD
  CORE["lib/api/core.dart"] --> ROUTE["lib/api/route"]
  ROUTE --> STORE["lib/model/store.dart"]
  STORE --> MSG["message_list.dart"]
  MSG --> ML["widgets/message_list.dart"]
  NREC["notifications/receive.dart"] --> STORE
```

## Trying it
```bash
flutter channel main
flutter upgrade
flutter run
tools/check
```

## Cost and gotchas
Free app; you need an account on a Zulip server. Development follows Flutter's `main` branch, with no pinned version.

## What it is not
Not the Zulip server.
Not compatible with servers earlier than 9.0.

## Alternatives
- zulip-mobile: the old React Native application, replaced.

## For you
Skip: install it only if your team uses Zulip; nothing to take for data work, apart from good testing discipline.
