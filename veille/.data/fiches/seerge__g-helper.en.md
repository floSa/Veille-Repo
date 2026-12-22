# seerge/g-helper

> **Lightweight alternative** to Armoury Crate for controlling Asus laptops on Windows.

## The problem
The manufacturer's utility is heavy just to change mode, GPU or fan curve.

## What it actually does
A single executable sets performance modes, GPU, refresh rate, battery and lighting.
It goes through the ASUS System Control Interface and the modes stored in the BIOS.
It shows an FPS and temperature overlay and supports the ROG Ally.

## How it is wired
```mermaid
flowchart TD
  SET["Settings.cs"] --> MC["ModeControl.cs"]
  SET --> GPU["GPUModeControl.cs"]
  INP["InputDispatcher.cs"] --> MC
  MC --> ACPI["AsusACPI.cs"]
  GPU --> ACPI
  OVL["HardwareOverlay.cs"] --> HC["HardwareControl.cs"]
```

## Trying it
No command documented: download the executable from the releases.

## Cost and gotchas
Free, Asus hardware required. The README warns that misuse can cause instability.

## What it is not
Neither a driver nor firmware, and it does not improve performance at equal settings.
No support for other brands.

## Alternatives
No alternative named in the README apart from the manufacturer's tool.

## For you
Skip unless your laptop is an Asus: it is a hardware utility, unrelated to data or AI.
