# iNavFlight/inav

> **Flight controller firmware with navigation** for drones, flying wings, rovers and boats.

## The problem
An autonomous drone needs position hold, return to launch and missions.

## What it actually does
Runs on F4, AT32, F7 and H7 controllers.
Offers position and altitude hold, return to launch and waypoint missions.
Handles OSD, Blackbox logging and telemetry (MAVLink, CRSF).
Is configured with INAV Configurator.

## How it is wired
```mermaid
flowchart TD
  CMK["CMakeLists.txt"] --> MAIN["src/main"]
  SH["build.sh"] --> CMK
  LIB["lib/main"] --> MAIN
  BL["src/bl"] --> MAIN
  BRD["board/"] --> BL
  TST["src/test"] --> MAIN
```

## Trying it
No command documented: download the firmware and flash it with the configurator.

## Cost and gotchas
Drone hardware required. STM32 F411 boards are no longer supported, and neither are GPS units older than UBLOX M8 since INAV 9.

## What it is not
Not PC software nor a consumer simulator.
Old filtering settings may require recalibration.

## Alternatives
No alternative named in the README.

## For you
Skip: embedded systems for drones, no direct link to data or AI.
