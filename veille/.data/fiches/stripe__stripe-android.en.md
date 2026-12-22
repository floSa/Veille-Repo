# stripe/stripe-android

> **Official Stripe SDK** to take payments in an Android application.

## The problem
Collecting a bank card yourself exposes you to PCI compliance and 3D Secure authentication. Rewriting it all is long and risky.

## What it actually does
Provides a ready-to-use payment sheet (PaymentSheet) and low-level APIs for a custom interface. Card data goes straight to Stripe. Native 3D Secure is handled. Separate modules cover identity, financial connections, onramp and Connect.

## How it is wired
```mermaid
flowchart TD
  SC["stripe-core/src"] --> PC["payments-core/src API Stripe"]
  UIC["stripe-ui-core/src"] --> PUI["payments-ui-core/src"]
  PUI --> PS["paymentsheet/src"]
  PC --> PS
  D3["3ds2sdk/src 3D Secure"] --> PC
  PS --> EXA["paymentsheet-example"]
```

## Trying it
No documented command. Installation is a line in `build.gradle`:
```bash
implementation 'com.stripe:stripe-android:23.25.2'
```

## Cost and gotchas
You need a Stripe account and its keys; payments are billed by the service. Android 6.0 minimum, `compileSdkVersion` 36, Kotlin 2.3.10, and a Compose UI version compatible with the SDK's.

## What it is not
Not an independent means of payment: without Stripe, the SDK is useless. It does not cover iOS. The monthly dependency updates may conflict with yours.

## Alternatives
No alternative named in the README.

## For you
Skip: it is a mobile payment SDK, unrelated to data or MLOps work, unless you sell in an Android app.
