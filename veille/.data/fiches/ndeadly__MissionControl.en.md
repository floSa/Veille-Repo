# ndeadly/MissionControl

> **Module that makes a modded Nintendo Switch accept controllers from other consoles.**

## The problem
The Switch does not natively accept PlayStation, Xbox or Wii controllers over Bluetooth.

## What it actually does
An Atmosphère system module that presents the controllers as Pro Controllers, up to eight, with rumble and motion where compatible.
Pairing and remapping through the native menus, settings through an `.ini` file.

## How it is wired
```mermaid
flowchart TD
  M["mcmitm_main.cpp"] --> BT["bluetooth_mitm/"]
  M --> BTM["btm_mitm/"]
  M --> USB["mc_usb_handler.cpp"]
  BT --> CM["controller_management.cpp"]
  CM --> SW["switch_controller.cpp"]
  DS["dualshock4_controller.cpp"] --> SW
```

## Trying it
No command: extract the release zip to the root of the SD card, then reboot.

## Cost and gotchas
A "hackable" console with Atmosphère is required, version 1.12.3 minimum on firmware 23.6.0+. Risk of an online ban.

## What it is not
No Bluetooth LE or wired USB controllers, and no waking the console.

## Alternatives
- sys-con (cathery): USB controllers, usable at the same time.

## For you
Skip it: game console tinkering, of no professional interest.
