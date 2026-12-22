# RevenueCat/purchases-flutter

> **Flutter plugin** that manages in-app purchases and subscriptions through the RevenueCat service.

## The problem
Integrating StoreKit and Google Play Billing, then validating receipts, requires two implementations and a server.
Tracking the state of a subscription between iOS and Android is a source of errors.

## What it actually does
It wraps StoreKit, Google Play Billing and the RevenueCat backend behind a Dart API.
Receipt validation happens server-side, with webhooks and subscription status tracking.
Metrics (conversion, MRR, churn) and integrations are announced on the service side.
Satellite packages add UI screens and AdMob.

## How it is wired
```mermaid
flowchart TD
  UI["purchases_ui_flutter"] --> LIB["lib/purchases_flutter.dart"]
  ADM["purchases_admob_flutter"] --> LIB
  LIB --> MOD["lib/models"]
  LIB --> AND["android"]
  LIB --> IOS["ios/purchases_flutter"]
  LIB --> WEB["lib/web"]
```

## Trying it
No command documented: you need to add `purchases_flutter` to the dependencies in the `pubspec.yaml` file.

## Cost and gotchas
The code is MIT, but it depends on the RevenueCat backend and an account; pricing is not detailed in the README.
Xcode 14+, Kotlin 2.1+, iOS 13+ and Android 5+ are required.

## What it is not
It is not a standalone payment engine: without the service, the SDK loses its point.
Nor is it a replacement for the Apple and Google stores.

## Alternatives
No alternative named in the README.

## For you
Skip for a data or MLOps profile: it is a mobile monetization tool, unrelated to your pipelines.
