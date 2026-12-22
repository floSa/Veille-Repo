# e2002/yoradio

> **A web radio firmware for ESP32 boards with a screen and controls.**

## The problem
Building an internet radio on ESP32 means assembling audio, screen, controls and web interface.

## What it actually does
Plays streams through an I2S DAC or a VS1053 module, or an SD card.
Handles many screens, buttons, encoder, remote control.
Web interface, MQTT, Telnet and Home Assistant component.
Plugin system still in progress.

## How it is wired
```mermaid
flowchart TD
  INO["yoRadio.ino"] --> S["src/main.cpp"]
  O["myoptions.h"] --> S
  MQ["mqttoptions.h"] --> S
  P["examples/plugins"] --> S
  S --> D["data interface web"]
  HA["HA/custom_components"] --> MQ
```

## Trying it
No shell command documented: compiling and uploading are done in the Arduino IDE.

## Cost and gotchas
Hardware to buy. Arduino IDE 2.x not supported (1.8.19) and ESP32 core 2.0.0+.
The initial access point has a public password, effectively changed by configuring Wi-Fi.

## What it is not
It is not a ready-to-use device or a broadcasting service.

## Alternatives
None named as a competitor; KaRadio is cited for importing its lists.

## For you
Skip it for work: nice electronics tinkering, with no link to data.
