# mavlink/qgroundcontrol

> A **ground control station** for MAVLink-compatible drones, including PX4 and ArduPilot.

## The problem
Flying and tuning an autonomous drone requires an interface to prepare missions, follow telemetry and calibrate sensors.

## What it actually does
Plans missions with waypoints, surveys and inspections.
Displays the flight live with map, instruments and GStreamer video.
Guides calibration and lets you edit parameters.
Tracks several vehicles and provides a MAVLink inspector and log analysis.

## How it is wired
```mermaid
flowchart TD
  OP["Operateur"] --> LM["LinkManager.cc"]
  LM --> MAV["MAVLinkProtocol.h"]
  MAV --> REG["MultiVehicleManager.h"]
  REG --> VEH["Vehicle.h"]
  MIS["MissionController.cc"] --> VEH
  OP --> MIS
  OP --> VID["VideoManager.cc"]
```

## Trying it
No documented command: download the stable version, building being described in the developer guide.

## Cost and gotchas
Free, on Windows, macOS, Linux, Android and iOS. You need a MAVLink-compatible drone or simulator to get anything out of it.

## What it is not
It is not an autopilot: flight is handled by PX4 or ArduPilot on the vehicle. It is not a general-purpose data analysis tool.

## Alternatives
No alternative named in the README.

## For you
Skip it except for a drone project, where flight logs could feed an analysis, since the tool is aimed at piloting and not data.
