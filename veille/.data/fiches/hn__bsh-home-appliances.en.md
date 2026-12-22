# hn/bsh-home-appliances

> **Reverse engineering** of the D-Bus of Bosch and Siemens home appliances, for home automation tinkerers.

## The problem
The inner workings and protocol of these appliances are not public, which forces going through the cloud.

## What it actually does
Documents the hardware, wiring and D-Bus-2 frame format (9600 baud, CRC16-XMODEM).
Provides frame loggers, an analysis page, an open-dbus2 Arduino stack and an ESPHome component.
Also explains firmware reading and serial number decoding.

## How it is wired
```mermaid
flowchart TD
  LOG["bsh-dbus-logger"] --> HTML["bsh-dbus-analyzer.html"]
  YAML["bsh-dbus-wm14s750.yaml"] --> CMP["bshdbus.cpp"]
  CTB["contrib/*.yaml"] --> CMP
  CMP --> SEN["sensor"]
  MGR["DBus2Manager.cpp"] --> MQ["MqttGateway.cpp"]
```

## Trying it
No documented command. The `bsh-dbus-analyzer.html` page opens in the browser.

## Cost and gotchas
Real electrical danger: the bus may not be isolated from earth. Never connect the computer and the appliance at the same time. You need an ESP32 and an adapter.

## What it is not
Not an official product nor a complete specification. The findings apply to "EP" boards of one generation. Part of it is explicitly hypothetical.

## Alternatives
None retained: the README cites complementary adapters and Trammell Hudson's research, without a named repository.

## For you
Watch if you do local home automation: a nice source of sensor data, provided you master electricity.
