# nisargjhaveri/WirelessAndroidAutoDongle

> **Raspberry Pi image** that adds wireless Android Auto to a car limited to a cable.

## The problem
Some car stereos only accept Android Auto over a USB cable.
Commercial adapters cost money and remain closed boxes.

## What it actually does
An external Buildroot tree produces an SD card image for several Raspberry Pis.
The dongle pairs over Bluetooth, opens a Wi-Fi network, then relays Android Auto traffic over USB without modifying it.
The README announces a connection in under 30 seconds.
Settings are made in `aawgd.conf`, on the SD card.

## How it is wired
```mermaid
flowchart TD
  DK["Dockerfile + docker-compose.yml"] --> BR["buildroot"]
  BR --> CF["configs defconfig"]
  CF --> PK["package"]
  CF --> BD["board"]
  PK --> IMG["Image SD Raspberry Pi"]
  BD --> IMG
```

## Trying it
No command documented in the README: download the pre-built image and flash it onto an SD card, or follow BUILDING.md.

## Cost and gotchas
You need a compatible Raspberry Pi, an SD card and a USB data cable, not just a power cable.
The USB OTG port is mandatory; the wrong port blocks the connection.

## What it is not
It is not a way to add Android Auto to a car that lacks it.
The author says they have tested only very few car stereos and cars.

## Alternatives
None named in the README.

## For you
Skip it for your data work: it is automotive embedded tinkering, unrelated to AI or MLOps.
