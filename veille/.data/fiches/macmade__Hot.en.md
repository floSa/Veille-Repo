# macmade/Hot

> A **macOS menu bar application** showing heat-related CPU throttling.

## The problem
A Mac that heats up slows down without saying so.
You cannot tell whether the slowness comes from the code or from thermal throttling.

## What it actually does
On Intel: temperature, CPU speed limit, scheduler limit and number of available CPUs.
On Apple Silicon: temperature and the system's thermal pressure, with a sensor graph.
The text turns orange below 60% speed or as soon as the pressure is not nominal.

## How it is wired
```mermaid
flowchart TD
  ad["ApplicationDelegate.swift"] --> th["ThermalLog.swift"]
  th --> tts["TemperatureToString.swift"]
  th --> pts["PressureToString.swift"]
  ad --> gw["GraphWindowController.swift"]
  gw --> gv["GraphView.swift"]
  ad --> pw["PreferencesWindowController.swift"]
```

## Trying it
```bash
# Aucune commande documentée dans le README.
```

## Cost and gotchas
Free (MIT), macOS only.
The information differs between Intel and Apple Silicon; last push in July 2024.

## What it is not
Not a cooling or fan control tool.
The CPU speed limit is not available on Apple Silicon.

## Alternatives
No alternative named in the README.

## For you
Skip it unless you train models locally on a Mac: there, it tells you whether heat is skewing your timing measurements.
