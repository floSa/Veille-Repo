# akaMrNagar/Mindful

> **Android app** that limits screen time and blocks distractions, offline.

## The problem
Social networks and short videos eat up focus time.

## What it actually does
Focus sessions, per-app limits, internet blocking through a local VPN.
Usage statistics, notification grouping, bedtime mode and parental control.
The Flutter interface drives native Android code.

## How it is wired
```mermaid
flowchart TD
  MN["lib/main.dart"] --> IN["lib/initializer.dart"]
  IN --> MA["lib/mindful_app.dart"]
  MA --> UI["lib/ui"]
  UI --> PV["lib/providers"]
  PV --> CO["lib/core"]
  CO --> AA["android/app"]
```

## Trying it
No documented command.

## Cost and gotchas
Free, GPL-2.0. According to the author, the network permission serves the local VPN.
Last push in August 2025.

## What it is not
According to the README, it is not available on iOS.
It is not a VPN to a remote server.

## Alternatives
None named in the README.

## For you
Skip for work, since it is a personal wellbeing tool with little activity.
