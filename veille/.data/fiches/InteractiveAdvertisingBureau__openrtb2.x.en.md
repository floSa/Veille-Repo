# InteractiveAdvertisingBureau/openrtb2.x

> **OpenRTB 2.6 and later specification for real-time advertising auctions.**

## The problem
Without a common protocol, advertising platforms cannot exchange bids and responses in an interoperable way.

## What it actually does
The specification is in `2.6.md`, with an implementation guide.
A protobuf schema translates the auction objects.
Roughly monthly publication; the major version only changes on a breaking change.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> S["2.6.md"]
  R --> I["implementation.md"]
  S --> P["openrtb.proto"]
  I --> P
  M["proto/Makefile"] --> P
```

## Trying it
No documented command: you read the specification.

## Cost and gotchas
Free to read, but no license declared in the catalogue.
The README excludes all warranty and leaves compliance (GDPR) to the user.

## What it is not
Neither an auction server nor an SDK.
The version number alone is not enough to spot the monthly additions: look at the date code.

## Alternatives
- InteractiveAdvertisingBureau/AdCOM: the common advertising object model, complementary.

## For you
Skip, unless you have an adtech assignment: it is then the reference for understanding the fields of bid streams.
