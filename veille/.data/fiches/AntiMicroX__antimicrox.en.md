# AntiMicroX/antimicrox

> Maps gamepad buttons to keys, the mouse or macros.

## The problem
Many desktop applications and games do not handle gamepads.

## What it actually does
Maps gamepads to keyboard, mouse, scripts and macros, with several sets of settings.
Automatic profiles based on the active window (limited under Wayland), SDL2 configuration.
Partial control via D-Bus.

## How it is wired
```mermaid
flowchart TD
  E1["sdleventreader.cpp"] --> E2["inputdaemon.cpp"]
  E2 --> M1["joystick.cpp"]
  M1 --> M3["joybutton.cpp"]
  U2["xmlconfigreader.cpp"] --> M1
  M3 --> O1["eventhandlerfactory.cpp"]
  O1 --> O2["uinputeventhandler.cpp"]
  O1 --> O3["winsendinputeventhandler.cpp"]
```

## Trying it
```bash
flatpak install flathub io.github.antimicrox.antimicrox
antimicrox --help
```

## Cost and gotchas
Free, GPL-3.0. The project is looking for a maintainer, and the Flatpak package may work poorly under Wayland.

## What it is not
Not under active development: limited support, with no new features planned.
Not documented for macOS.

## Alternatives
- antimicro: earlier repositories, abandoned, cited for history.

## For you
Skip it: gaming or accessibility comfort, outside your field.
