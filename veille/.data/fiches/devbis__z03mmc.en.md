# devbis/z03mmc

> **Zigbee firmware** for the Xiaomi LYWSD03MMC sensor, intended for local home automation.

## The problem
This temperature sensor speaks Bluetooth, while many home automation setups run on Zigbee.

## What it actually does
Replaces the firmware: temperature, humidity and battery measurements as ZCL clusters, display, calibration, OTA updates. Compatible with Zigbee2MQTT, ZHA and HOMEd.

## How it is wired
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> M["common/main.c"]
  M --> D["device.c"]
  D --> S["shtv3_sensor.c"]
  S --> Z["zcl_sensorCb.c"]
  Z --> A["zb_appCb.c"]
  D --> L["lcd.c"]
```

## Trying it
```sh
docker buildx build --target export --output type=local,dest=build .
python3 TLSR825xComFlasher.py -p /dev/ttyUSB0 wf 0 z03mmc.bin
```

## Cost and gotchas
You need the sensor, a Zigbee coordinator and, for wired flashing, a USB-serial adapter with a resistor. A failed flash may require a full erase.

## What it is not
Does not work with MiHome or deCONZ. Not suitable for sensors other than this model.

## Alternatives
- pvvx/ATC_MiThermometer: custom firmware staying on Bluetooth.
- atc1441/ATC_MiThermometer: first Bluetooth version.

## For you
Skip it unless you have a home measurement collection project: it is embedded firmware, far from the job.
