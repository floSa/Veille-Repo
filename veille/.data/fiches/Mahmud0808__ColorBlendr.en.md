# Mahmud0808/ColorBlendr

> **Android application** that changes Material You colours, with root, Shizuku or ADB.

## The problem
Android draws its colours from the wallpaper and leaves few settings.

## What it actually does
Generates palettes from the wallpaper or a chosen colour, with saturation and brightness sliders.
Manual override of shades, backup, shared themes and control through Tasker.

## How it is wired
```mermaid
flowchart TD
  A["app/src"] --> M["materialcolorutilities"]
  A --> P["colorpickerdialog"]
  A --> L["libadb"]
  A --> S["systemstubs"]
  G["app/build.gradle.kts"] --> A
```

## Trying it
No installation command documented: install the APK, grant the permissions, choose the mode.
Removing a Dual Messenger profile, cited in the FAQ, goes through:
```bash
adb shell pm list users
```

## Cost and gotchas
Android 12+; without root the settings are limited.
On OneUI, Samsung system apps do not change.

## What it is not
It is neither a launcher nor an icon pack.

## Alternatives
None named in the README.

## For you
Skip: phone customisation, unrelated to data or AI.
