# lynnswap/NeoSimulator

> **Lightweight macOS app for displaying and controlling Apple simulators.**

## The problem
Working with the iPhone, iPad, Watch, TV and Vision Pro simulators calls for a lighter interface.
The README does not detail the grievances.

## What it actually does
Displays the simulators as long as the app is open, with a sidebar and inspector.
Talks to CoreSimulator and CoreDevice through native bindings. Device Hub remains selectable.

## How it is wired
```mermaid
flowchart TD
  A["AppDelegate.swift"] --> U["DeviceWindowController.swift"]
  U --> K["DeviceSession.swift"]
  A --> S["NeoSimulatorSidebar"]
  S --> M["SimulatorManagerModel.swift"]
  M --> H["SimulatorHostController.swift"]
  H --> IO["CoreSimulator.swift"]
  IO --> N["NativeBindings.swift"]
```

## Trying it
No documented command: download the DMG from Releases and drag the app into Applications.

## Cost and gotchas
Free (MIT). Apple Silicon Mac, macOS 26.4+, Xcode 27+ with the simulator runtimes.

## What it is not
Not a simulator in itself: it relies on Xcode's.
Runs neither on Intel nor outside macOS.

## Alternatives
- Device Hub: the alternative display host, chosen in the settings.

## For you
Skip it: an Apple development tool, outside your data and AI profile.
