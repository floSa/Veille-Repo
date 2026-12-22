# LoopKit/LoopKit

> **iOS building blocks** for building your own closed-loop insulin delivery application.

## The problem
Developing a closed-loop application means rewriting storage, insulin-on-board calculations and input screens.

## What it actually does
It provides storage via HealthKit and Core Data, data types, calculations such as insulin on board and basic screens. MockKit simulates devices for tests and the example application.

## How it is wired
```mermaid
flowchart TD
  dev["DeviceManager"] --> ins["InsulinKit"]
  dev --> glu["GlucoseKit"]
  carb["CarbKit"] --> ins
  ins --> ui["LoopKitUI"]
  mock["MockKit"] --> dev
  tests["LoopKitTests"] --> ins
```

## Trying it
No command documented in the README.

## Cost and gotchas
iOS development required. This is a high-risk medical domain: an error can endanger a person.

## What it is not
It makes no therapy decision and does not communicate with pumps: those libraries are maintained separately.

## Alternatives
Loop: the complete application built on LoopKit.

## For you
Skip outside connected health: specialised Swift building blocks, with no documented machine learning.
