# ResistanceTo/MiniWatts

> **Battery and charging monitor for iPhone and iPad, through private APIs.**

## The problem
iOS shows neither the power actually received nor the temperatures during charging.
A charger's advertised power is only a ceiling.

## What it actually does
Reads the power and thermal sensors: input power, share reaching the battery, heat losses.
Keeps a history of sessions, with widget, live activity and floating counter.
No networking code.

## How it is wired
```mermaid
flowchart TD
  IOK["IOKitBattery.swift"] --> PM["PowerMonitor.swift"]
  HID["HIDSensors.swift"] --> PM
  THM["ThermalMonitor.swift"] --> PM
  PM --> MOD["Model - PowerSnapshot"]
  MOD --> ROOT["RootView.swift"]
  MOD --> PUB["WidgetPublisher.swift"]
  PUB --> WGT["BatteryWidget.swift"]
```

## Trying it
```bash
./scripts/build-ipa.sh
TEAM_ID=ABCDE12345 ./scripts/build-ipa.sh signed
```

## Cost and gotchas
Installed outside the App Store, to be signed with an Apple ID; with a free account, it expires after seven days.
Verified on an iPhone Air only: other models may display wrong values.

## What it is not
Not a battery health tool: health and cycle counts are filtered by iOS.
Not a wall wattmeter.

## Alternatives
None named in the README.

## For you
Skip: an iOS diagnostic gadget, with no data or AI use.
