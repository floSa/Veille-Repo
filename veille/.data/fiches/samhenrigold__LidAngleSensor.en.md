# samhenrigold/LidAngleSensor

> **macOS utility** showing the MacBook's screen angle, with an optional creak.

## The problem
The angle sensor's value is not exposed to the user.

## What it actually does
Reads the sensor and shows the angle in the window and the menu bar.
Turns the angle into sound: a door creak or a theremin.

## How it is wired
```mermaid
flowchart TD
  APP["LidAngleSensorApp.swift"] --> CV["ContentView.swift"]
  CV --> LAS["LidAngleSensor.swift"]
  LAS --> HC["HardwareCompat.swift"]
  CV --> AC["AudioController.swift"]
  AC --> CR["CreakAudioEngine.swift"]
  AC --> TH["ThereminAudioEngine.swift"]
```

## Trying it
```bash
brew install lidanglesensor
```

## Cost and gotchas
MacBook required; reported not to work on some M1/M2 models. Tested on an M4; building requires Xcode.

## What it is not
Not a hardware monitoring tool: it is a gadget.
The sensor is hard-coded.

## Alternatives
No repository named; the README mentions a Python library that accesses the sensor.

## For you
Skip: a hardware curiosity, with no professional use.
