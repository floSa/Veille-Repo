# hbashton/DS4Windows

> **Fork of DS4Windows** for remapping PlayStation and Switch controllers on Windows PCs.

## The problem
PC games make poor use of haptic feedback and non-Xbox controllers, especially over Bluetooth.

## What it actually does
Remaps buttons, macros and gyroscope, with per-game profiles activated automatically.
Emulates Xbox 360, Xbox One/Series, DualShock 4, DualSense and Switch 2 Pro.
Passes DualSense haptics over Bluetooth and converts audio into vibrations.
`DS4Forms` windows, `DS4Control` logic, device reading by `DS4Library`.

## How it is wired
```mermaid
flowchart TD
  AP["App.xaml.cs"] --> FO["DS4Forms (WPF)"]
  FO --> CT["DS4Control"]
  CT --> LB["DS4Library/DS4Device.cs"]
  FO --> TR["Translations/Strings.*.resx"]
  TS["DS4WindowsTests"] --> CT
  PK["installer/Product.wxs"] --> AP
```

## Trying it
No command documented: install the x64 executable from the Releases, then pick a profile.

## Cost and gotchas
Windows 10 or 11 x64 and the Visual C++ runtime. Installation adds the VIIPER backend, a USB/IP driver and HidHide.
Current builds are release candidates; some features require support from the game.

## What it is not
Not a Sony or Nintendo product.
The adaptation to Nintendo motors does not reproduce the resistance of adaptive triggers.

## Alternatives
- Jays2Kings, Ryochan7 and Schmaldeo: original works cited, with no comparison in the README.

## For you
Skip: game controller handling, unrelated to a data or MLOps profile.
