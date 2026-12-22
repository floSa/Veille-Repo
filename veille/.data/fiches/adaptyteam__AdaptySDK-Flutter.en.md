# adaptyteam/AdaptySDK-Flutter

> **Flutter SDK** for in-app subscriptions, backed by the Adapty service, for mobile app publishers.

## The problem
In-app purchases require receipt validation, trial management and server-side refunds.

## What it actually does
Exposes a Dart API relayed to native iOS and Android modules.
Displays purchase flows created in a no-code editor.
Allows A/B tests of prices and paywalls without releasing a version.
Provides subscription analytics in the service.

## How it is wired
```mermaid
flowchart TD
  EX["example/lib/main.dart"] --> E["lib/adapty_flutter.dart"]
  E --> S["lib/src"]
  S --> AN["android/src"]
  S --> IO["ios/adapty_flutter"]
  T["test"] --> S
```

## Trying it
```bash
flutter config --enable-swift-package-manager
```
This command only concerns Flutter 3.32 to 3.43; installation is described in the external guide.

## Cost and gotchas
Flutter 3.32, iOS 15, Xcode 26 minimum. The README does not give the service's pricing.
The validation logic stays with Adapty.

## What it is not
Not a standalone solution: without the service, the SDK is useless.
The open code does not cover the server.

## Alternatives
None cited in the README.

## For you
Skip: mobile monetisation, with no link to data or MLOps.
