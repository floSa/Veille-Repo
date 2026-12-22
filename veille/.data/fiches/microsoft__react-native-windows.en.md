# microsoft/react-native-windows

> **Windows support for React Native**, meant for JavaScript application developers on PC and Xbox.

## The problem
React Native does not natively target Windows without an extension.

## What it actually does
A native C++ core (`vnext`) renders React applications on Windows 10 SDK devices.
JavaScript packages drive it, with an end-to-end test application.
The new Fabric architecture targets native composition and WinAppSDK.

## How it is wired
```mermaid
flowchart TD
  RNW["packages/@react-native-windows"] --> MRN["vnext/Microsoft.ReactNative"]
  SH["vnext/Shared"] --> MRN
  MSO["vnext/Mso"] --> MRN
  EXT["vnext/external"] --> MRN
  E2E["packages/e2e-test-app-fabric"] --> MRN
  ADO[".ado/ci-pipeline.yml"] --> E2E
```

## Trying it
No command documented in the README; it refers to the getting started guide.

## Cost and gotchas
Free. Windows 10 SDK devices required and a Windows development toolchain to install.

## What it is not
Not the whole of React Native: it is the Windows extension.
Not for macOS, handled separately.

## Alternatives
No alternative named in the README.

## For you
Ignore, since desktop applications in React are far from data and MLOps.
