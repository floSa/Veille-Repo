# delia-cheminot/mona-hrt

> **Local mobile app for tracking hormone treatments, for people on hormone therapy.**

## The problem
Tracking doses, stock and reminders without entrusting health data to a server.

## What it actually does
Manages treatment schedules, reminders and missed doses.
Decrements the stock at each intake.
Simulates estradiol levels in monotherapy.
Keeps all data on the device.

## How it is wired
```mermaid
flowchart TD
  MN["main.dart"] --> UI["lib/ui"]
  UI --> CT["notification_planner.dart"]
  CT --> SV["backup_service.dart"]
  SV --> DT["lib/data"]
  I18["lib/i18n"] --> UI
  FL["fastlane"] --> AN["android et ios"]
```

## Trying it
No documented command. The app is announced for iOS and Android.

## Cost and gotchas
Free with no subscription; data is local only, so plan a backup.
AGPL-3.0 with an exception for app store distribution.

## What it is not
Not a medical device or advice: for information only.
The graph is a simulation, not a blood measurement.

## Alternatives
No alternative repository named in the README.

## For you
Skip it for work: a Flutter health app with no data or AI component to reuse.
