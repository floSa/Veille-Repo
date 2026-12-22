# wled/WLED

> **ESP32 firmware** driving addressable LEDs over wifi, for tinkerers and lighting installers.

## The problem
Controlling LED strips or matrices means writing the effects, networking and interface yourself.

## What it actually does
Offers more than 200 effects, segments, 2D and HUB75 matrices, sound-reactive effects, presets, a mobile app, JSON and HTTP APIs, MQTT, E1.31 and Art-Net. Usermods extend the firmware.

## How it is wired
```mermaid
flowchart TD
  UI["data/index.htm"] --> SV["wled_server.cpp"]
  MQ["mqtt.cpp"] --> CR["wled.cpp"]
  SV --> CR
  CR --> FX["FX.cpp"]
  FX --> LED["led.cpp"]
  LED --> BUS["bus_manager.cpp"]
  UM["um_manager.cpp"] --> CR
```

## Trying it
No command documented in the README, which points to kno.wled.ge.

## Cost and gotchas
Free firmware under EUPL-1.2, hardware to buy (ESP32, LEDs). Not advised for people prone to photosensitive epilepsy.

## What it is not
Not a server to install on a PC: it runs on the microcontroller. No liability is accepted for hardware damage.

## Alternatives
Not documented.

## For you
Skip at work, since this is embedded lighting; keep it for a hobby.
