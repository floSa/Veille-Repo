# segmentio/analytics_flutter

> **Segment SDK for Flutter**, for mobile developers who send analytics events.

## The problem
Wiring each analytics tool separately into a mobile application multiplies the code.
A single collector simplifies routing.

## What it actually does
The segment_analytics package collects events.
Plugins connect them to Adjust, AppsFlyer, Firebase and to advertising identifiers (AdvertisingID, IDFA).
An example application shows the integration.

## How it is wired
```mermaid
flowchart TD
  LB["example/lib main.dart"] --> CO["packages/core"]
  LB --> PL["packages/plugins"]
  PL --> CO
  AND["example/android"] --> LB
  IOS["example/ios"] --> LB
  WEB["example/web"] --> LB
```

## Trying it
No command documented in the README.

## Cost and gotchas
A Segment account is required; beta subject to Segment's First Access terms. Check consent before collecting identifiers.

## What it is not
It is not a standalone analytics tool: the data goes to Segment.
It is not an announced stable version.

## Alternatives
No alternative named in the README.

## For you
Skip unless your organization already uses Segment with Flutter: otherwise it imposes a SaaS for a beta.
