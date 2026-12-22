# okwasniewski/MiniSim

> Small macOS menu bar app that launches Android emulators and iOS simulators.

## The problem
Starting an emulator forces you to open a heavy IDE or remember commands.

## What it actually does
It lists devices via xcrun and the Android SDK emulator, then launches them with a shortcut.
It cold boots, mutes audio, copies name, UDID or ADB identifier and deletes simulators.
It accepts default launch flags and custom commands.

## How it is wired
```mermaid
flowchart TD
  menu["Menu.swift"] --> list["DeviceListSection.swift"]
  list --> disc["DeviceDiscoveryService.swift"]
  list --> act["ActionExecutor.swift"]
  act --> sh["Shell.swift"]
  as["LaunchDeviceCommand.swift"] --> act
  custom["CustomCommandService.swift"] --> act
```

## Trying it
```bash
brew install --cask minisim
```

## Cost and gotchas
Free; you need Xcode and Android Studio properly configured.

## What it is not
Not an emulator: it drives those already installed.
Does not work outside macOS.

## Alternatives
None named in the README.

## For you
Skip: a comfort tool for mobile developers, no use in data or AI.
