# LoopKit/Loop

> **iOS application template** for building your own automated insulin delivery system.

## The problem
Managing diabetes requires constant dose adjustments based on blood glucose.

## What it actually does
The app computes doses in `Loop/Managers` from blood glucose data, on top of the LoopKit frameworks (storage and calculations).
Extensions cover Apple Watch, widget, Siri and status.

## How it is wired
```mermaid
flowchart TD
  LC["LoopCore"] --> LOOP["Loop/Managers : dosage"]
  COM["Common"] --> LOOP
  VIEW["Loop/Views"] --> LOOP
  LOOP --> WID["Loop Widget Extension"]
  LOOP --> INT["Intent Extension Siri"]
  COM --> WA["WatchApp Extension"]
```

## Trying it
No command documented in the README; installation is referred to the Loop Docs.

## Cost and gotchas
The project declares itself highly experimental and not approved for therapy.
The licence is not identified by GitHub.

## What it is not
It is neither a certified medical device nor a ready-to-install application.
A configuration error can endanger health.

## Alternatives
Not documented: the README names no competitor.

## For you
Skip outside a personal medical need, since this is a life-critical domain; a dosing algorithm cannot be reused in data science without clinical expertise.
