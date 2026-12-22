# rt-bishop/Look4Sat

> **Radio satellite tracking** and pass prediction on Android, for radio amateurs.

## The problem
Knowing when a satellite passes over your home requires up-to-date orbital calculations and your exact position.

## What it actually does
Predicts positions and passes up to 10 days ahead, offline. Displays polar trajectory, transmitters, footprint and ground track on a map. Celestrak and SatNOGS data, more than 9000 active satellites. Import of custom TLE files.

## How it is wired
```mermaid
flowchart TD
  AP["app/src"] --> FR["feature/radar"]
  AP --> FP["feature/passes"]
  FR --> PR["core/presentation"]
  FP --> DM["core/domain"]
  PR --> DM
  DT["core/data"] --> DM
```

## Trying it
No command documented in the README.

## Cost and gotchas
Set the station position before any calculation. Update the TLEs every week. GPL-3.0 applies to redistributions.

## What it is not
Not an orbital mechanics library to import as is. Not a radio receiver driver according to the README. The Raspberry Pi version is an independent project.

## Alternatives
- Gpredict: cited inspiration, on desktop.
- Look4Sat-rPi: independent port for Raspberry Pi OS.

## For you
Skip it for work: a radio hobby application, with nothing for a data pipeline.
