# woocommerce/woocommerce-android

> **An Android app for managing a WooCommerce store, for merchants and contributors.**

## The problem
A merchant needs to follow and manage their store from their phone, without going through the web admin.

## What it actually does
Code of the mobile app and of a watch version. API access goes through the internal FluxC library; a design system and an AI assistant module complete `libs/`. Build, UI tests and release are tooled with Buildkite, Maestro and fastlane.

## How it is wired
```mermaid
flowchart TD
  WOO["WooCommerce/src"] --> FLX["libs/fluxc"]
  WOO --> DS["libs/store-design-system"]
  WOO --> AI["libs/ai-assistant"]
  WEAR["WooCommerce-Wear/src"] --> FLX
  BK[".buildkite"] --> WOO
  FL["fastlane"] --> WOO
```

## Trying it
```bash
git clone https://github.com/woocommerce/woocommerce-android.git
cd woocommerce-android
./gradlew assembleVanillaDebug
./gradlew :WooCommerce:testVanillaDebugUnitTest
```

## Cost and gotchas
Android Studio, a secrets file to fill in and developer OAuth2 tokens. Proprietary libraries such as ML Kit are used.

## What it is not
It is not WooCommerce itself nor a shopping app template for buyers.

## Alternatives
None named in the README.

## For you
Skip, because it is a GPL business mobile client, with no data or AI component reusable outside its context.
