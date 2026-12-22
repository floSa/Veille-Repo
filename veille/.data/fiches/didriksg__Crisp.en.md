# didriksg/Crisp

> **macOS app** to control external displays (sharpness, brightness, presets), for Mac users.

## The problem
macOS shows some external displays blurry or too small and does not adjust their brightness.

## What it actually does
HiDPI scaling, brightness and volume over DDC, presets, arrangement and virtual displays.
Control through Shortcuts and through `crispctl`, whose JSON output suits scripts.
A skill can be installed for Claude Code or Codex.

## How it is wired
```mermaid
flowchart TD
  CLI["crispctl main.swift"] --> SRV["CrispControlServer.swift"]
  SRV --> MGR["DisplayManager.swift"]
  PANEL["MenuBarView.swift"] --> MGR
  MGR --> BR["BrightnessService.swift"]
  BR --> DDC["DDCService.swift"]
  PRE["PresetService.swift"] --> BR
```

## Trying it
```bash
brew install --cask crisp
crispctl display list
crispctl brightness set <display> 40
crispctl preset apply Night
```

## Cost and gotchas
Free, MIT, macOS 14 minimum. Admin password once per display for fine scaling.
Accessibility required for the brightness keys; DDC depends on the monitor.

## What it is not
Not as complete as BetterDisplay or Lunar, as the README acknowledges.
Not available outside macOS.

## Alternatives
- BetterDisplay: deeper, for advanced settings.
- Lunar: likewise, oriented to brightness.
- MonitorControl: cited in the comparison, for a simpler need.

## For you
Watch it if you work on a Mac with a blurry external display; otherwise, nothing for data.
