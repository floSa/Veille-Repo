# MaikuB/flutter_local_notifications

> **Flutter plugin** for displaying local notifications on mobile, desktop and web.

## The problem
Each system handles local notifications with its own native API.
Writing them one by one in a Flutter application is tedious.

## What it actually does
The main plugin exposes a Dart API and routes according to the platform.
Android, iOS and macOS go through native code; Linux, Windows and web implement a common interface.
Android scheduling relies on a dedicated receiver.

## How it is wired
```mermaid
flowchart TD
  F1["flutter_local_notifications_plugin.dart"] --> F2["platform_flutter_local_notifications.dart"]
  F2 --> P["flutter_local_notifications_platform_interface"]
  F2 --> A["FlutterLocalNotificationsPlugin.java"]
  F2 --> I["FlutterLocalNotificationsPlugin.m"]
  P --> L["notifications_manager.dart"]
  P --> W["plugin.cpp"]
```

## Trying it
No command documented in this README: see each package's README and the example application.

## Cost and gotchas
Platform-specific settings are needed.
The catalogue shows no licence at the root: check in the packages before use.

## What it is not
It is not a service for push notifications sent from a server.
It can only be used in a Flutter application.

## Alternatives
None named in the README.

## For you
Skip outside Flutter application development: the building block is unrelated to data or MLOps.
