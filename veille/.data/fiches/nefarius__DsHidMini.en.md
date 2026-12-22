# nefarius/DsHidMini

> **Windows driver** exposing DualShock 3 controllers and PS1/PS2 adapters as HID devices.

## The problem
Windows does not properly support the DualShock 3.

## What it actually does
A user-mode driver, USB and Bluetooth (with BthPS3), with multiple modes: DirectInput, XInput, DualShock 4. Handles rumble, LEDs and motion sensors, configured through ControlApp.

## How it is wired
```mermaid
flowchart TD
  APP["ControlApp"] --> SDK["SDK IPC"]
  SDK --> D["driver/"]
  INC["include Ds3Types.h"] --> D
  X["XInputBridge"] --> D
  S["setup MSI"] --> D
```

## Trying it
```bash
.\build.cmd Compile
```
To use it, get the installer from the Releases.

## Cost and gotchas
Free, Windows 10/11 only. The author warns of fraudulent sites: stick to the repository and nefarius.at.

## What it is not
Neither a Sony product nor an emulator. Bluetooth also requires BthPS3.

## Alternatives
ScpToolkit, FireShock: related projects cited by the author.

## For you
Skip it: useful for playing with an old controller, no data or AI use.
