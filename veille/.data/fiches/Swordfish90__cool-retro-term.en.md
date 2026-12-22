# Swordfish90/cool-retro-term

> **Terminal emulator** mimicking cathode-ray screens, for Linux and macOS.

## The problem
An ordinary terminal lacks the charm of old screens; here the need is aesthetic.

## What it actually does
Displays a qmltermwidget-based terminal with CRT screen effects.
Shaders are precompiled according to the enabled effects.
Colors, fonts and effects are set through the context menu.

## How it is wired
```mermaid
flowchart TD
  M["main.cpp"] --> Q["main.qml"]
  Q --> T["TerminalWindow.qml"]
  T --> S["ShaderTerminal.qml"]
  S --> F["terminal_dynamic.frag"]
  T --> B["BurnInEffect.qml"]
  Q --> P["SettingsWindow.qml"]
```

## Trying it
No documented command: AppImage, dmg or distribution package.

## Cost and gotchas
Qt6 required. No license detected by the catalog; check before reusing the code.

## What it is not
Not for Windows, and not a terminal designed for productivity.

## Alternatives
No alternative named in the README.

## For you
Skip it: visual pleasure with no effect on your work.
