# stripe/stripe-ios

> Stripe **iOS payment SDK**, to integrate cards, Apple Pay and identity verification.

## The problem
Collecting card numbers yourself imposes PCI compliance and strong authentication.

## What it actually does
Ready-to-use screens (PaymentSheet) and low-level APIs.
Sensitive data goes straight to Stripe.
Native 3D Secure, card scanning, Identity and Connect modules.

## How it is wired
```mermaid
flowchart TD
  C["StripeCore"] --> P["StripePayments"]
  C --> U["StripeUICore"]
  U --> PU["StripePaymentsUI"]
  P --> PU
  PU --> S["StripePaymentSheet"]
  D["Stripe3DS2"] --> P
```

## Trying it
```bash
bundle install && bundle exec fastlane stripeios_tests
```

## Cost and gotchas
Stripe account needed; transaction fees apply (amounts not documented here).
The SDK collects fraud prevention data; iOS 15+.

## What it is not
It cannot be used for digital goods consumed within the app: Apple imposes its in-app purchases.

## Alternatives
None named in the README.

## For you
Skip: a mobile payment building block, outside your data and AI field.
