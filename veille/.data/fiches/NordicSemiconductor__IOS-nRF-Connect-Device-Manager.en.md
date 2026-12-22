# NordicSemiconductor/IOS-nRF-Connect-Device-Manager

> **Swift library for updating the firmware of embedded devices over Bluetooth LE.**

## The problem
Updating microcontrollers remotely requires implementing the SMP protocol and its modes.

## What it actually does
Implements McuManager and SUIT: image upload, test, reset, confirmation, files, statistics and logs.
`iOSOtaLibrary` fetches the packages via nRF Cloud.

## How it is wired
```mermaid
flowchart TD
  P["Package.swift"] --> M["McuManager.swift"]
  P --> O["iOSOtaLibrary/Source"]
  S["podspec"] --> M
  E["Example AppDelegate.swift"] --> M
  E --> O
  O --> M
```

## Trying it
No documented shell commands: add the URL via SPM, or `pod 'iOSMcuManagerLibrary'`.

## Cost and gotchas
Free (Apache-2.0). The default `.confirmOnly` mode does not recover from a failed boot.
Calls from the main thread; SUIT limited to SHA256.

## What it is not
It is not the old NordicDFU library.
Not usable without an SMP-compatible device.

## Alternatives
None retained: the README cites the old McuManager library, no longer maintained.

## For you
Skip: mobile and IoT firmware, unless you have an embedded project with Nordic sensors.
