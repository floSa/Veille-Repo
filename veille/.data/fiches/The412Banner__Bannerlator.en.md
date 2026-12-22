# The412Banner/Bannerlator

> Personal fork of Winlator to run Windows games on Android devices.

## The problem
PC games do not run on Android without a compatibility and instruction translation layer.

## What it actually does
Runs Windows programs with Wine or Proton, Box64 or FEX, and DXVK or VKD3D.
Imports Steam, Epic, GOG and Xbox libraries, with cloud saves and per-game settings.
Offers a controller-driven interface.

## How it is wired
```mermaid
flowchart TD
  DL["DownloadManagerActivity.kt"] --> CT["ContainerManager.java"]
  CT --> SE["GameSessionForegroundService"]
  SE --> PR["proot.c"]
  PR --> WN["Wine et Proton"]
  WN --> BX["Box64 et FEX"]
  WN --> VK["DXVK et VKD3D"]
```

## Trying it
No command documented in the part read: install one of the published APKs.

## Cost and gotchas
The Linux Steam client is limited to Adreno GPUs, with about 755 MB of runtime. The author states they offer no support and develop with the help of Claude.

## What it is not
It is not an official version of Winlator nor a general-purpose product: it is tuned for the author's hardware.

## Alternatives
- star-emu/star: the original base, archived.

## For you
Skip it: game emulation on mobile, outside your scope.
