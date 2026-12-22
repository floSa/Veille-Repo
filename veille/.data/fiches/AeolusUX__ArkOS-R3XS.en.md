# AeolusUX/ArkOS-R3XS

> An **archive page** of ArkOS images for handheld consoles of the R3XS family.

## The problem
These consoles have different screens and require the matching image and screen configuration.

## What it actually does
The README points to ArkOS 2.0 images hosted elsewhere.
It explains the screen selection mode at boot through button combinations.
HTML pages identify the screen from the dtb file; text files keep the old versions.

## How it is wired
```mermaid
flowchart TD
  C["_config.yml"] --> L["_layouts/default.html"]
  L --> R["README.md"]
  R --> D["tools/dtbIdentify.htm"]
  D --> E["tools/dtbdataextract.html"]
  R --> A["tools/v0.txt à v4_3.txt"]
```

## Trying it
No command documented: download the image and flash it to an SD card.

## Cost and gotchas
Free. Do not change screen on the first boot, which takes up to ten minutes. External links whose longevity is not guaranteed.

## What it is not
Not the source code of the system: links and documentation. An archived repository, without a licence.

## Alternatives
No alternative repository named in the README.

## For you
Skip it: retro gaming on a handheld console, unrelated to your job.
