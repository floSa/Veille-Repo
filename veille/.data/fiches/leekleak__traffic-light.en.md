# leekleak/traffic-light

> **Android app** for tracking network usage and data plans, with no data collection.

## The problem
Android settings track a data plan poorly, especially with several SIM cards.

## What it actually does
Tracks the plan, shows widgets and a status bar indicator, and keeps a history. Three variants: Full, Play (without Shizuku) and Lite (without Shizuku, iPerf3 or Internet permission).

## How it is wired
```mermaid
flowchart TD
  AP["app/src/"] --> CO["core/src/"]
  AP --> IP["iperfIntegration/"]
  AP --> SH["shizukuIntegration/"]
  CO --> SC["app/schemas/"]
  BP["baselineprofile/"] --> AP
```

## Trying it
No documented command; download one of the three variants.

## Cost and gotchas
Free. Multi-SIM tracking in the full version goes through Shizuku, which must be set up. LLM-generated contributions are strongly discouraged.

## What it is not
Neither a firewall nor a packet analyzer: it measures volumes.

## Alternatives
None cited in the README as a replacement; it says it is inspired by Internet Speed Meter and GlassWire.

## For you
Skip it for professional monitoring, it is a personal phone utility.
