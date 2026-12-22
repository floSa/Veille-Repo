# mossyhub/openautolink

> **Android Automotive application that displays Android Auto or CarPlay on the vehicle screen.**

## The problem
Some cars running Android Automotive OS do not offer phone projection.
The usual alternative involves an added box or dongle.

## What it actually does
A single application handles Android Auto (USB and wireless, with a companion app) and CarPlay over USB.
It can send maps to the driver's screen and supplies electric vehicle data to Google Maps.
Wireless CarPlay does not work in the maintainer's vehicle.

## How it is wired
```mermaid
flowchart TD
  COMP["companion/src - appli compagnon"] --> APP["app/src - appli AAOS"]
  CP["carplay-lab/src"] --> APP
  APP --> BR["bridge/openautolink"]
  BR --> SBC["bridge/sbc"]
  DB["desktop-builder/oal_builder - AAB"] --> PK["desktop-builder/packaging"]
  SC["scripts - build android"] --> APP
```

## Trying it
No documented shell command. Installation on GM goes through creating an AAB on oal.mossyg.com then through a Google Play internal test.

## Cost and gotchas
$25 Google Play fee on first registration; CarPlay requires your own authentication pair.
On GM, two USB prompts at each plug-in; the driver-screen video replaces the native navigation.

## What it is not
It is not an Apple-certified product, nor a replacement for the car's system.
The APK cannot be sideloaded on a locked GM.

## Alternatives
None named in the README.

## For you
Skip it: an automotive embedded project, outside your data and AI field, unless you drive a GM under AAOS.
