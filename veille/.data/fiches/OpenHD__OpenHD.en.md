# OpenHD/OpenHD

> Long-range **video and telemetry link** using ordinary Wi-Fi adapters, for drones.

## The problem
Standard Wi-Fi is not suited to low-latency video over long distances.

## What it actually does
Configures the Wi-Fi adapter in broadcast mode, close to an analogue video transmitter.
Carries high-definition video, two-way telemetry, audio and remote control on one channel.
Ready-to-use images and a ground application (QOpenHD) complete the core.

## How it is wired
```mermaid
flowchart TD
  CM["ohd_common"] --> VI["ohd_video"]
  CM --> TE["ohd_telemetry"]
  VI --> IF["ohd_interface WiFi"]
  TE --> IF
  BR["Buildroot/openhd"] --> VI
  SY["systemd services"] --> IF
```

## Trying it
No documented command. Use the images from the OpenHD-ImageBuilder repository and the wiki.

## Cost and gotchas
Hardware to buy: embedded computers and compatible Wi-Fi adapters. Radio regulations apply.

## What it is not
It is not a regular Wi-Fi network or a flight controller.
Software without warranty, GPL-3.0 licence.

## Alternatives
None named in the README; wifibroadcast is cited as the origin.

## For you
Skip, unless you have an onboard vision project on a drone, since this is radio and hardware.
