# dortania/OpenCore-Legacy-Patcher

> **Python tool** that installs recent macOS versions on Macs Apple no longer supports.

## The problem
Working Macs, some dating back to 2007, are shut out of new system versions.

## What it actually does
Generates an OpenCore configuration and applies system patches: graphics, wifi, USB and others, with native OTA updates. A wx interface drives the EFI build and the patches from datasets and bundled files.

## How it is wired
```mermaid
flowchart TD
  E["application_entry.py"] --> G["wx_gui/"]
  G --> EFI["efi_builder/"]
  G --> SP["sys_patch/"]
  EFI --> D["datasets/"]
  SP --> D
  EFI --> K["payloads/Kexts"]
  CI["ci_tooling"] --> E
```

## Trying it
No command documented in the README, which points to the guide and to building from source.

## Cost and gotchas
Free. Penryn processor minimum, clean install or upgrade only. Official support from Big Sur to Sonoma according to the note, with Sequoia also listed.

## What it is not
Not an Apple-supported solution: the system patches can break on an update. Installations already patched by other tools are not taken over.

## Alternatives
- dosdude1 (patchers): recommended by the README for Mojave and Catalina.

## For you
Skip it unless you have an old Mac to keep going, as there is no link with data or AI.
