# libusb/hidapi

> Cross-platform C library for talking to USB and Bluetooth HID devices.

## The problem
Each system exposes HID devices through a different interface.

## What it actually does
A common API to enumerate, read and write reports.
Windows, Linux hidraw, libusb and macOS backends.
Links as a shared library or embeds as one source file per platform.

## How it is wired
```mermaid
flowchart TD
  API["hidapi.h"] --> LX["linux/hid.c"]
  API --> LU["libusb/hid.c"]
  API --> MA["mac/hid.c"]
  API --> WN["windows/hid.c"]
  CM["CMakeLists.txt"] --> API
  HT["hidtest"] --> API
```

## Trying it
```bash
sudo apt install libhidapi-dev
```

## Cost and gotchas
A udev rule is needed on Linux without root. The libusb backend ignores Bluetooth. Writing at random can break a device.

## What it is not
Does not give access to keyboards and mice excluded from hidraw.

## Alternatives
- hidapitester: console application to try a device without coding.

## For you
Worth watching for reading USB HID sensors in a data collection; otherwise irrelevant.
