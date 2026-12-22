# Adyen/adyen-ios

> **Adyen's iOS payment SDK; the documented branch, v6, is in alpha.**

## The problem
Integrating several payment methods into an iOS app is complex and sensitive.

## What it actually does
Provides one component per payment method, with a session flow or an advanced flow.
Encrypts card data and handles authentication actions.
Only card, Apple Pay, BLIK, ACH and instant payments are available in v6.

## How it is wired
```mermaid
flowchart TD
  CHK["AdyenCheckout"] --> CORE["Adyen/Core"]
  CHK --> CARD["AdyenCard"]
  CHK --> COMP["AdyenComponents"]
  CHK --> ACT["AdyenActions"]
  CARD --> UI["AdyenUI"]
  CARD --> ENC["AdyenEncryption"]
  DEMO["Demo"] --> CHK
```

## Trying it
```bash
pod install
```
After adding `pod 'Adyen'`, or through Swift Package Manager.

## Cost and gotchas
An Adyen merchant account and your own server; do not use `ADYEN_SERVER_API_KEY` client-side in production.
iOS 16+; for production, take the v5 branch.

## What it is not
No Drop-in in v6, and the API may still change.
The MIT licence does not make the service free.

## Alternatives
- Adyen/adyen-ios, `v5` branch: the recommended stable version.

## For you
Skip: a mobile payment SDK, outside the data and AI field.
