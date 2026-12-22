# echavet/MitsubishiCN105ESPHome

> **ESPHome firmware** to control a Mitsubishi heat pump locally through the CN105 port.

## The problem
Official remote control goes through the manufacturer's network.
The remote offers little visibility into how the unit is operating.

## What it actually does
An external component talks to the unit over UART, without blocking the ESPHome loop.
It exposes a climate entity to Home Assistant or MQTT, with vanes, compressor frequency and energy depending on the model.
Lossnay units are supported.

## How it is wired
```mermaid
flowchart TD
  CL["components/cn105/climate.py"] --> CN["cn105.cpp"]
  CN --> RS["request_scheduler.cpp"]
  RS --> HW["hp_writings.cpp"]
  CN --> HR["hp_readings.cpp"]
  HR --> FP["frame_parser.h"]
  CN --> HA["Home Assistant"]
```

## Trying it
```bash
esphome run myfirmware/clim-chambre-awox.yaml --device
```
The device port or address follows `--device`. The component is added in YAML through `external_components`.

## Cost and gotchas
You need an ESP32 or ESP8266, a 5 V / 3.3 V level shifter, a connector and a bit of soldering. ESPHome 2025.7 minimum.

## What it is not
Not an official solution: the protocol was reverse-engineered, at your own risk.
Not all units handle all features.

## Alternatives
- geoffdavis/esphome-mitsubishiheatpump: the original component this one is adapted from.
- SwiCago/HeatPump: the underlying Arduino protocol library.

## For you
Worth watching if you want consumption time series at home with a Mitsubishi, otherwise off topic.
