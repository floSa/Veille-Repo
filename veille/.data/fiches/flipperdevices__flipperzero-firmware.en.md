# flipperdevices/flipperzero-firmware

> **Official Flipper Zero firmware**, for tinkerers and developers of applications on this device.

## The problem
Without the sources, it is impossible to modify or extend the device's behaviour.

## What it actually does
Provides the embedded services and applications, in C, on top of the Furi kernel.
The storage API serialises access to the SD card, also used by RPC and JavaScript.
The `fbt` tool builds and flashes over USB or a debug probe.

## How it is wired
View limited to storage, based on the diagram provided.
```mermaid
flowchart TD
  SET["storage_settings.c"] --> API["storage_external_api.c"]
  RPC["rpc_storage.c"] --> API
  JS["js_storage.c"] --> API
  API --> PR["storage_processing.c"]
  PR --> EXT["storages/storage_ext.c"]
  EXT --> SD["Carte SD"]
```

## Trying it
```bash
git clone --recursive https://github.com/flipperdevices/flipperzero-firmware.git
./fbt
./fbt flash_usb
```

## Cost and gotchas
Free code, GPL-3.0, but you have to buy the device. A failed flash can be recovered with the documented recovery procedures.

## What it is not
Not a firmware for other hardware.
Many ideas belong in external applications rather than in the firmware.

## Alternatives
No alternative named in the README.

## For you
Ignore it, since it is embedded work on a specific gadget, nothing for data or MLOps.
