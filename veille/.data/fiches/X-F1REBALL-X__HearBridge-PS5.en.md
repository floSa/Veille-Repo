# X-F1REBALL-X/HearBridge-PS5

> Payload for a jailbroken PS5 that sends game and system audio to a Bluetooth headset.

## The problem
The PS5 does not handle ordinary Bluetooth headsets well for game and system audio.

## What it actually does
An ELF file is sent to the console's loader (port 9021) and controlled from a web page served by the console (port 6767). It uses the internal Bluetooth chip or a USB dongle (Realtek RTL8761BU, CSR8510). An optional ESP32-S3 or S2 board keeps Tempest 3D audio available.

## How it is wired
```mermaid
flowchart LR
    A["Audio PS5"] --> B["Charge utile HearBridge : ELF"]
    B --> C["Bluetooth interne"]
    B --> D["Clé USB Bluetooth"]
    C --> E["Casque"]
    D --> E
    F["ESP32 : sortie USB 3D"] --> B
```
Simplified diagram based on the sheet, no diagram provided.

## Trying it
```sh
export PS5_PAYLOAD_SDK=/opt/ps5-payload-sdk
make ps5
make test
```

## Cost and gotchas
Free, but you need a jailbroken PS5. The internal chip shared with the controller can cause dropouts: a USB dongle is advised for gaming. Only the RTL8761BU is tested on hardware.

## What it is not
Not a tool for an unmodified console. It has nothing to do with data or AI work.

## Alternatives
No alternative named in the README (a PS4 and browser family is mentioned).

## For you
Ignore: a hobby tool for a jailbroken console, outside the data, AI or MLOps scope.
