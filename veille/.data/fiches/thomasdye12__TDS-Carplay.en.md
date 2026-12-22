# thomasdye12/TDS-Carplay

> **iOS application** showing videos and screen mirroring on a CarPlay screen, when not driving.

## The problem
CarPlay does not let you watch videos or freely mirror the phone screen.

## What it actually does
Plays videos, offers a browser and mirrors the screen via ReplayKit.
Includes AirPlay reception, a local HTTP server and a share extension.
Several features visible in the tree are not verified by the code analysis.

## How it is wired
```mermaid
flowchart TD
  M["MainView.swift"] --> S["TDSVideoMainScreen.swift"]
  S --> B["webview.swift"]
  S --> P["CustomVideoPlayerViewController.swift"]
  BR["SampleHandler.swift"] --> H["HTTPServer.swift"]
  H --> C["ScreenCaptureManager.swift"]
  A["TDSAirPlayReceiverManager.swift"] --> SC["CarPlaySceneDelegate.swift"]
```

## Trying it
No command documented: download the code, change the bundle IDs, build and run.

## Cost and gotchas
An Apple development environment is required; the TestFlight beta is full.
Personal, non-commercial use only; do not use while driving.

## What it is not
Neither an application distributed on the App Store nor free software.

## Alternatives
None named in the README.

## For you
Skip: in-car entertainment with a restrictive license, unrelated to data or AI.
