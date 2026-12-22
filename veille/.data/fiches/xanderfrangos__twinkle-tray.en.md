# xanderfrangos/twinkle-tray

> **Adjusts the brightness** of external displays from the Windows taskbar.

## The problem
Windows does not control the brightness of external monitors: you have to use their buttons.

## What it actually does
Per-display sliders in the notification area.
Adjustment by time of day or idle state, keyboard shortcuts, contrast via DDC/CI.
An Electron app with native DDC/CI and WMI modules.

## How it is wired
```mermaid
flowchart TD
  EL["electron.js"] --> MON["Monitors.js"]
  MON --> DDC["node-ddcci"]
  MON --> WMI["wmi-bridge"]
  EL --> PAN["panel.js"]
  PAN --> BP["BrightnessPanel.jsx"]
  LS["light-sensor.js"] --> EL
```

## Trying it
```bash
winget install xanderfrangos.twinkletray
```

## Cost and gotchas
Enable DDC/CI on the monitor. Some docks, VGA/DVI or display models respond badly.

## What it is not
Nothing for Linux or macOS. The Chocolatey and Scoop packages are unofficial.

## Alternatives
None named in the README.

## For you
Skip for work: a small Windows desktop comfort.
