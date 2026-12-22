# espressif/esp-csi

> **Espressif examples** for capturing Wi-Fi channel state on ESP32 and detecting presence or motion.

## The problem
Detecting a presence or a gesture without a camera or a worn sensor requires fine radio measurements.

## What it actually does
Examples transmit and receive CSI frames (via a router or between boards), analyse them with Python scripts and show activity detection.
A demo offers on-site training and in-browser monitoring, and one example sends to RainMaker.

## How it is wired
```mermaid
flowchart TD
  SEND["csi_send"] --> RECV["csi_recv"]
  ROUT["csi_recv_router"] --> GTL["tools : analyse"]
  RECV --> GTL
  RECV --> CON["console_test"]
  CON --> WSD["wifi_sensing_demo"]
  CON --> RMK["connect_rainmaker"]
```

## Trying it
No documented command in the README, which points to each example's README.

## Cost and gotchas
You need ESP32 boards and ESP-IDF. PCB antennas are directional, and tests are preferably run with nobody around.

## What it is not
It is not a ready-to-use activity recognition product: accuracy depends on the environment and is not quantified.
Privacy must be taken into account for any presence detection.

## Alternatives
- ESPectre: cited by the README, motion detection with Home Assistant integration.

## For you
Watch for a learning project on signals: CSI provides cheap time series to classify, but you need hardware.
