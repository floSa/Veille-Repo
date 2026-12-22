# flowdriveai/flowpilot

> **Driver assistance system** derived from openpilot, running on a PC or an Android phone.

## The problem
openpilot targets specific hardware; some want these functions on a machine they already own.

## What it actually does
Provides adaptive cruise control, lane centring, collision and lane departure warnings, driver monitoring.
Vision and localisation modules feed the control, which commands the car.
Can be tested in simulation with CARLA.

## How it is wired
```mermaid
flowchart TD
  MD["selfdrive/modeld"] --> CO["selfdrive/controls"]
  LD["selfdrive/locationd"] --> CO
  CO --> CA["selfdrive/car"]
  CO --> LG["selfdrive/loggerd"]
  AN["android"] --> CO
```

## Trying it
No command documented. Installation is described on the project wiki.

## Cost and gotchas
Hardware to buy (panda, cables, compatible car) and a flowdrive account.
Cameras, CAN and GPS are logged, with a perpetual right over the data granted to flowdrive.

## What it is not
Neither a product nor autonomous driving: alpha software for research.
Legal compliance remains your responsibility. No push since September 2024.

## Alternatives
- openpilot: the project it derives from.

## For you
Ignore it: real physical risk, stalled project and broad data collection.
