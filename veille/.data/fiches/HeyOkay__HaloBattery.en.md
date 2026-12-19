# HeyOkay/HaloBattery

> Windows application that shows the battery of the mouse, keyboard and headset in the notification area.

## The problem
The battery level of wireless peripherals is locked inside each manufacturer's own software.

## What it actually does
One ring per device in the system tray: orange from 21 to 30%, red below the threshold (20% by default), charging animation. Direct reading via 2.4 GHz receiver, USB cable or Bluetooth, without manufacturer software. Per-device adjustable alert, 12 languages. Written in C# (NativeAOT).

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A["Récepteur / USB / Bluetooth"] --> B["Processus natif HaloBattery.exe"]
  B --> C["Icônes de la barre d'état"]
  B --> D["Réglages WinUI 3 (processus enfant)"]
  B --> E["diagnostics.txt"]
```

## Trying it
Install `HaloBattery-<version>-setup.exe` from the Releases, or extract the portable ZIP then run `HaloBattery.exe`. No command line documented.

## Cost and gotchas
Free. Windows 10/11 x64 only. You must close Synapse, G HUB and other tools that monopolize the receiver. The diagnostic report contains MAC addresses and serial numbers: mask them before posting it.

## What it is not
Not cross-platform (neither Linux nor macOS). Not all devices are supported: the protocols come from open projects and community captures.

## Alternatives
The manufacturers' software (Synapse, G HUB) that this tool replaces.

## For you
Ignore: Windows desktop utility unrelated to data, AI or MLOps.
