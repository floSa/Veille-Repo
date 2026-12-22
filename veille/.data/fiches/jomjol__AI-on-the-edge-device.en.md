# jomjol/AI-on-the-edge-device

> **ESP32-CAM firmware that reads water, gas or electricity meters with an on-board model.**

## The problem
Old meters do not communicate.
Reading them by hand gives no time series.

## What it actually does
Photographs the meter at intervals, aligns the image, crops the zones and reads the digits with TensorFlow Lite on the board.
Publishes via MQTT, InfluxDB or REST, with Home Assistant integration.
Web interface and OTA updates.

## How it is wired
```mermaid
flowchart TD
  FC["ClassFlowControll.cpp"] --> TAKE["ClassFlowTakeImage.cpp"]
  FC --> ALI["ClassFlowAlignment.cpp"]
  FC --> CNN["ClassFlowCNNGeneral.cpp"]
  CNN --> TFL["CTfLiteClass.cpp"]
  FC --> POST["ClassFlowPostProcessing.cpp"]
  POST --> MQ["interface_mqtt.cpp"]
  POST --> IF["interface_influxdb.cpp"]
```

## Trying it
No command documented in the README: flash with the web installer, Flash Tool or ESPtool, then prepare the SD card.

## Cost and gotchas
ESP32-CAM board for under 10 euros, FAT SD card and a case to print.
The first flash is done over USB.

## What it is not
Not a general vision solution: it is designed for meters.
Accuracy is not quantified in the README.

## Alternatives
None cited in the README.

## For you
Adopt if you want a concrete case of embedded AI plugged into InfluxDB or MQTT, at a very low hardware cost.
