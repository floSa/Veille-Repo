# adaptyteam/AdaptySDK-iOS

> **iOS SDK for in-app subscriptions and paywalls, connected to the Adapty service.**

## The problem
Validating receipts and tracking subscriptions requires a server and many edge cases.
Changing a paywall otherwise requires a new release.

## What it actually does
Wraps StoreKit and the Adapty API: purchases, access, server-side validation.
Natively displays flows created in a no-code editor, with A/B tests and analytics.
A bridge serves cross-platform frameworks.

## How it is wired
```mermaid
flowchart TD
  ADP["Adapty+Activate"] --> STK["StoreKit"]
  ADP --> BCK["Backend"]
  ADP --> PLC["Placements"]
  PLC --> UIB["UIBuilder"]
  UIB --> AUI["AdaptyUI"]
  AUI --> PLG["AdaptyPlugin"]
```

## Trying it
No documented command; usage in code:
```swift
Adapty.activate("YOUR_APP_KEY")
```

## Cost and gotchas
Adapty account and application key required; pricing not detailed in the README.
Customers' purchase data goes through their service.

## What it is not
Not a standalone solution: the code is open, the service is not.

## Alternatives
None named in the README.

## For you
Skip it: monetisation of iOS applications, outside your data profile.
