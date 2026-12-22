# Teskann/QuaX

> Free, tracker-free Android client for reading X, forked from Fritter.

## The problem
The official app tracks the user and imposes its feed.

## What it actually does
Follows accounts, groups subscriptions into feeds, searches and reads articles.
Saves posts offline and downloads media.
Subscriptions and settings stay local.

## How it is wired
```mermaid
flowchart TD
  MN["lib/main.dart"] --> HM["home_screen.dart"]
  HM --> TW["tweet.dart"]
  TW --> CL["client/client.dart"]
  CL --> AC["client/accounts.dart"]
  HM --> SB["subscriptions.dart"]
  SB --> DB["database/repository.dart"]
```

## Trying it
```bash
fvm install
fvm use
fvm flutter pub get
fvm flutter build apk --debug
```

## Cost and gotchas
An X account is required. Building needs Python and FVM.

## What it is not
It is not an official client: a change at X can break it.

## Alternatives
- Squawker: another path from the same heritage.
- Fritter: the original project.
- Quacker: another base of the fork.

## For you
Skip it: a mobile social client, of no use for your work.
