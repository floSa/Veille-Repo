# piotrmocko/mzd-v74-tweaks

> **USB installer** of customizations for the first-generation Mazda Connect screen.

## The problem
Modifying the stock infotainment system required command-line manipulations.

## What it actually does
26 tweaks: themes, icons, Android Auto or CarPlay navigation on the head-up display, games when stationary.
Can also unlock the touchscreen while driving and skip the safety warnings.
Backs up and restores `/jci` from the USB stick.
Each tweak has its manifest and scripts.

## How it is wired
```mermaid
flowchart TD
A1["usb/autorun.sh"] --> A2["usb/installer.sh"]
A2 --> A3["usb/lib"]
A2 --> A4["usb/ui/app.js"]
A3 --> B1["usb/tweaks"]
B1 --> B2["src/mazda/patches"]
C1["tools/validate.py"] --> B1
```

## Trying it
No command: extract the zip to the root of a FAT32 stick and plug it in, ignition on ACC.

## Cost and gotchas
Firmware `74.00.324` exactly; make the JCI backup first (20 to 30 minutes).
Risk for the vehicle system and the warranty; some options affect driving safety.

## What it is not
Not an official Mazda tool.
Incompatible with old firmware and MZD-AIO.

## Alternatives
None named as a replacement: MZD-AIO must be removed before use.

## For you
Skip, since this is a vehicle modification with no link to data or AI.
