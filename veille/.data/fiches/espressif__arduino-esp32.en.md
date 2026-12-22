# espressif/arduino-esp32

> **Arduino core for ESP32 chips**, to program connected devices.

## The problem
Without it, programming an ESP32 means going straight through Espressif's low-level SDK.

## What it actually does
Boots the system, then runs `setup` and `loop` of an Arduino sketch.
Provides libraries for buses, USB, Wi-Fi, Ethernet, BLE, Zigbee, Thread and Matter.
Adds a web server, an HTTP client with TLS, firmware updates and file systems.
Usable as an ESP-IDF component.

## How it is wired
```mermaid
flowchart TD
  MAIN["cores/esp32/main.cpp"] --> SK["sketch setup/loop"]
  SK --> API["Arduino.h"]
  API --> HAL["esp32-hal.h"]
  SK --> WIFI["WiFi.cpp"]
  SK --> HTTP["HTTPClient.cpp"]
  HTTP --> TLS["ssl_client.cpp"]
  SK --> OTA["Updater.cpp"]
```

## Trying it
No documented command in the README; see the online documentation.

## Cost and gotchas
Free, LGPL-2.1, but you need an ESP32 board. Moving from version 2.x to 3.x requires the migration guide.

## What it is not
Not an environment for a classic Arduino.
Not the ESP-IDF SDK itself.

## Alternatives
No alternative named in the README.

## For you
Skip unless you have a sensor project, as embedded work is outside data and MLOps; relevant if you need to collect field data.
