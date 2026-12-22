# keymapperorg/KeyMapper

> **Android application** that remaps keys and buttons to macros, for advanced users.

## The problem
Android does not let you freely change the role of the buttons on a phone, keyboard or gamepad.

## What it actually does
Binds triggers (long press, double press, combinations) to more than 100 actions.
Constraints by application, lock screen or media playing.
On-screen virtual buttons that can be remapped like real keys.
Judging by the code, a privileged bridge intercepts input and the mappings are stored with Room.

## How it is wired
```mermaid
flowchart TD
  APP["app/src"] --> BASE["base/src"]
  BASE --> SYSM["system/src"]
  BASE --> EVD["evdev/src"]
  BASE --> DAT["data/src : Room"]
  SYSM --> SYB["sysbridge/src"]
  API["api/src"] --> BASE
```

## Trying it
No command documented in the README, which refers to the online documentation.

## Cost and gotchas
No cost announced. Support depends on the device.
Gamepad triggers and joysticks are not handled.

## What it is not
It is not a desktop automation tool: Android only.
The GPL-3.0 licence requires derivatives to be redistributed under the same licence.

## Alternatives
None named in the README.

## For you
Skip, as it is a mobile usage comfort, with no value for data or MLOps work.
