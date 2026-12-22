# openshwprojects/OpenBK7231T_App

> Alternative firmware for Tuya modules and other chips, compatible with MQTT and Home Assistant.

## The problem
Tuya connected devices depend on the manufacturer's cloud.

## What it actually does
Replaces the firmware on many chips (Beken, ESP, Bouffalo, Realtek, etc.).
Offers Tasmota-style configuration, OTA, MQTT, scripts, sensor and LED drivers.
A Windows simulator allows testing.

## How it is wired
```mermaid
flowchart TD
  CFG["src/new_cfg.c"] --> DRV["src/driver"]
  DRV --> HAL["src/hal"]
  HAL --> ESP["platforms/ESP-IDF"]
  HAL --> BL["platforms/BL602"]
  BS["build_scripts"] --> CM["obk_main.cmake"]
  SIM["src/sim"] --> HAL
```

## Trying it
No command documented: use the binaries from the Releases tab; building is described in BUILDING.md.

## Cost and gotchas
Hardware to flash (UART, SPI or JTAG depending on the chip). Back up the original firmware. No licence declared.

## What it is not
Not universal: some chips are still in development (XR872, BK7252).

## Alternatives
- Tasmota and ESPHome: cited as equivalents to which OpenBeken is the alternative.

## For you
Watch for local home automation that feeds sensor data; otherwise off topic.
