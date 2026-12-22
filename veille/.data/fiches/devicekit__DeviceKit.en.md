# devicekit/DeviceKit

> **Replacement for UIDevice** in Swift to identify Apple devices.

## The problem
Apple model identifiers are raw and change with each new device.

## What it actually does
Value type giving model, family, simulator, battery, screen, sensors and disk space; code generated from a gyb template.

## How it is wired
```mermaid
flowchart TD
  G["Device.swift.gyb"] --> Y["gyb.py"]
  Y --> D["Device.generated.swift"]
  D --> P["Package.swift"]
  D --> PS["DeviceKit.podspec"]
  P --> T["Tests.swift"]
```

## Trying it
```bash
git submodule add https://github.com/devicekit/DeviceKit.git
```

## Cost and gotchas
iOS 11, tvOS 11 or watchOS 4 minimum. The model list means the library must be kept up to date.

## What it is not
Not an Android library, nor a telemetry tool.

## Alternatives
No alternative named in the README.

## For you
Skip it: Apple app development only.
