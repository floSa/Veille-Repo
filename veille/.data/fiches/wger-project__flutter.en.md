# wger-project/flutter

> Mobile **application** for tracking workouts, weight and nutrition, a client of the wger server.

## The problem
Logging your sessions and meals in a proprietary application leaves your data to a third party.

## What it actually does
Tracks exercises, sessions, weight and meal plans.
Talks REST with the wger server and synchronises via PowerSync.
Available on Play Store, F-Droid, App Store and Flathub.

## How it is wired
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> CORE["lib/core"]
  CORE --> FEAT["lib/features"]
  FEAT --> DB["lib/database"]
  DB --> PS["lib/powersync"]
  TST["test"] --> FEAT
```

## Trying it
No command in the README: install through the application stores.

## Cost and gotchas
Free, but the application relies on a wger server, self-hosted or third-party.

## What it is not
Not the server, which lives in another repository.
Not a coaching or medical advice tool.

## Alternatives
Undocumented in the README.

## For you
Skip for your job; useful only as a personal sports application.
