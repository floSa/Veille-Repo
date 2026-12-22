# facebook/idb

> **Command line tool** for automating iOS simulators and devices, including remotely.

## The problem
Xcode tools are hard to automate without a graphical interface, especially across a fleet of machines.

## What it actually does
A "companion" on macOS drives the target; a Python client calls it from anywhere.
Unit commands: list targets and apps, launch, test.
Relies on private frameworks used by Xcode.

## How it is wired
```mermaid
flowchart TD
  cli["idb/cli"] --> grpc["idb/grpc"]
  grpc --> comp["CompanionLib"]
  comp --> sim["FBSimulatorControl"]
  comp --> dev["FBDeviceControl"]
  sim --> core["FBControlCore"]
  dev --> core
  sim --> priv["PrivateHeaders"]
```

## Trying it
```bash
brew install facebook/fb/idb
pip3 install fb-idb
idb list-targets
idb launch com.apple.mobilesafari
```

## Cost and gotchas
macOS mandatory for the companion; Python 3.10 or later for the client; building requires macOS 15 and Xcode 26.

## What it is not
Does not work without a Mac on the target side.
Apple's private APIs can break with each version; the migration to Swift is under way.

## Alternatives
None named in the README.

## For you
Skip: iOS test automation, outside the data and AI scope.
