# hathach/tinyusb

> **A USB host and device stack in C** for microcontrollers, aimed at embedded developers.

## The problem
Writing a microcontroller's USB handling, with its interrupts and classes, is long and bug-prone.
Each chip has its quirks.

## What it actually does
Implements host and device roles with CDC, HID, MSC, MIDI, audio and other classes.
Allocates no dynamic memory and defers interrupts to tasks.
Works without an OS or with FreeRTOS, RT-Thread and Mynewt, on more than 50 microcontroller families.
Power Delivery support is at a very early stage.

## How it is wired
```mermaid
flowchart TD
  api["src/tusb.h"] --> run["src/tusb.c"]
  run --> osal["src/osal/osal.h"]
  run --> dev["src/device/usbd.c"]
  run --> host["src/host/usbh.c"]
  dev --> cdc["class/cdc/cdc_device.c"]
  host --> hub["src/host/hub.c"]
  port["portable/synopsys/dwc2"] --> dev
```

## Trying it
No command in the README excerpt; see the Getting Started guide and the `cdc_msc` example.

## Cost and gotchas
Free; you need a board and a C toolchain. Some families have known limits (isochronous losses on several WCH chips).

## What it is not
It is not a PC-side driver.
Support varies by chip: check the table before choosing.

## Alternatives
No alternative named in the README.

## For you
Ignore, unless you have an embedded sensor or device project to collect data: this is hardware engineering.
