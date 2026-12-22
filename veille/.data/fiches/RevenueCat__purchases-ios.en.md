# RevenueCat/purchases-ios

> **Swift SDK** to manage Apple in-app purchases and subscriptions through the RevenueCat service.

## The problem
Validating receipts server-side and tracking subscription state with StoreKit is painful.
You also need churn and recurring revenue metrics.

## What it actually does
Wraps StoreKit and talks to the RevenueCat backend for products, purchases and entitlements.
RevenueCatUI provides paywalls and a customer center.
The service brings receipt validation, webhooks, analytics and integrations.
Compatible with Swift and Objective-C.

## How it is wired
```mermaid
flowchart TD
  U1["RevenueCatUI/Templates"] --> S3["Sources/Paywalls"]
  U2["RevenueCatUI/CustomerCenter"] --> S1["Sources/Purchasing"]
  S3 --> S2["Sources/Networking"]
  S1 --> S2
  S1 --> S4["Sources/Logging"]
  T3["Examples/MagicWeather"] --> S1
```

## Trying it
```bash
# Aucune commande documentée. Installation via SPM, miroir conseillé :
# https://github.com/RevenueCat/purchases-ios-spm
```

## Cost and gotchas
MIT SDK, but a RevenueCat account is required; free sign-up to get started, pricing not detailed in the README.
Xcode 15 minimum, iOS 13 and macOS 10.15 and later.

## What it is not
Not a replacement for the App Store: it relies on StoreKit.
Not standalone: the server logic stays with RevenueCat.

## Alternatives
No alternative named in the README.

## For you
Skip for a data / AI / MLOps profile: useful only if you monetize an Apple application.
