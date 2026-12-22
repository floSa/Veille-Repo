# flutter-stripe/flutter_stripe

> Flutter plugin for taking payments through Stripe in Android, iOS and web applications.

## The problem
Integrating the native payment SDKs and strong authentication into a Flutter application is long and sensitive.

## What it actually does
It exposes Payment Sheet, card fields, Apple Pay, Google Pay and 3D Secure, with a common interface implemented for Android, iOS and web. Card data goes straight to Stripe. Web support is announced as very experimental and partial.

## How it is wired
```mermaid
flowchart TD
  LIB["example/lib/main.dart"] --> PI["stripe_platform_interface"]
  LIB --> SRV["example/server"]
  PI --> AND["stripe_android"]
  PI --> IOS["stripe_ios"]
  PI --> WEB["stripe_web"]
  WEB --> JS["stripe_js"]
```

## Trying it
```bash
dart pub add flutter_stripe
flutter build web --wasm
```

## Cost and gotchas
Stripe account and keys required, with a server to create the payments. Android imposes several settings (FlutterFragmentActivity, AppCompat theme). Digital goods often have to go through the store's in-app purchase.

## What it is not
It is not a payment backend. CardField and CardForm are being phased out in favour of Payment Sheet.

## Alternatives
None named in the README.

## For you
Ignore it in data and MLOps: useful only for taking payments from a Flutter application.
