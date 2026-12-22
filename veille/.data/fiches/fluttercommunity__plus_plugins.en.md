# fluttercommunity/plus_plugins

> **Set** of Flutter plugins giving access to battery, network, sensors and sharing.

## The problem
Calling native APIs from Flutter requires code specific to each platform.

## What it actually does
Provides independent plugins: battery, connectivity, device and package information, sensors, sharing, Android alarms and intents. Each one links Dart to a native implementation.

## How it is wired
```mermaid
flowchart TD
  APP["App Flutter"] --> B["battery_plus"]
  APP --> C["connectivity_plus"]
  APP --> SE["sensors_plus"]
  APP --> SH["share_plus"]
  APP --> AL["android_alarm_manager_plus"]
  AL --> OS["AlarmManager Android"]
```

## Trying it
No command documented: each plugin has its README and its page on pub.dev.

## Cost and gotchas
Free. Support varies by platform (`android_intent_plus` absent on iOS), and is on a best-effort basis from the maintainers.

## What it is not
Neither a framework nor official Flutter plugins.

## Alternatives
not documented

## For you
Ignore it unless you do Flutter mobile development: no use in a data or AI chain.
