# RevenueCat/purchases-kmp

> **Kotlin Multiplatform SDK for in-app purchases and subscriptions via the RevenueCat service.**

## The problem
StoreKit and Google Play Billing differ, and validating receipts server-side requires infrastructure.

## What it actually does
Offers a common API on Android, iOS and watchOS above the native SDKs, with subscription status tracking. Receipt validation and analytics are done by the RevenueCat server. Paywalls are reserved for iOS according to the prerequisites.

## How it is wired
```mermaid
flowchart TD
  UI["revenuecatui Paywall.kt"] --> CORE["core Purchases.kt"]
  CORE --> MOD["models"]
  CORE --> AND["Purchases.android.kt"]
  CORE --> APL["Purchases.apple.kt"]
  AND --> MAPA["mappings androidMain"]
  APL --> MAPI["mappings appleMain"]
```

## Trying it
No documented commands in the README, which points to the quickstart guide.

## Cost and gotchas
RevenueCat account and products configured in the stores. Java 8+, Kotlin 2.3.20+, Android 6 and iOS 13 minimum.

## What it is not
It is not a standalone payment server: the SDK is open, the service is hosted.

## Alternatives
None named: KobanKat is its former name.

## For you
Skip, unless you have a subscription mobile app, since it touches neither analytics data nor models.
