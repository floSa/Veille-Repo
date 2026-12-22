# AppHouseKitchen/AlDente-Charge-Limiter

> **macOS utility that caps battery charge, for MacBooks often plugged into mains power.**

## The problem
A MacBook kept permanently at 100% wears out its battery faster.
macOS does not always let you choose the cap.

## What it actually does
Sets a maximum charge between 20 and 100% from the menu bar.
Also allows discharging the battery while mains power is plugged in.
A privileged tool writes the SMC keys of the charging chip; the paid Pro version adds heat protection and calibration.

## How it is wired
```mermaid
flowchart TD
  CV["AlDente/ContentView.swift"] --> HLP["AlDente/Helper.swift"]
  HLP --> PRO["Common/HelperToolProtocol.swift"]
  PRO --> HT["HelperTool.swift"]
  HT --> SMC["SMC.swift"]
  LCH["Helper-Launchd.plist"] --> HT
```

## Trying it
No command documented in the README: download the application and follow the installation guide on the website.

## Cost and gotchas
Low-level functions, at your own risk; do a full cycle every two weeks to keep calibration.
Discharging disables closed-lid mode.

## What it is not
It is no longer open source software: the repository holds only old code and archives, the current version is proprietary.
Does not repair a degraded battery.

## Alternatives
None cited in the README.

## For you
Hardware comfort for a work MacBook plugged in all day, to be weighed knowing that the current code cannot be audited.
