# rxhanson/Rectangle

> macOS window **manager** using shortcuts and snap areas, inspired by Spectacle.

## The problem
macOS makes precise grid placement of windows tedious with the mouse.

## What it actually does
Shortcuts and drag-to-edge for halves, quarters, thirds and maximize.
Row or column layouts, ignored apps, actions via `rectangle://` URLs.
Configuration import and export as JSON.

## How it is wired
```mermaid
flowchart TD
  A["AppDelegate.swift"] --> S["SettingsWindow"]
  A --> C["WindowCalculation"]
  C --> U["Utilities"]
  C --> W["WindowAnimation"]
  T["RectangleTests"] --> C
```

## Trying it
```bash
brew install --cask rectangle
open -g "rectangle://execute-action?name=left-half"
```

## Cost and gotchas
Free; accessibility permission required, macOS 10.15 minimum.
License to be checked.

## What it is not
Does not move windows between desktops: Apple provides no public API.
Some apps enforce a minimum size.

## Alternatives
- Rectangle Pro: adds moving windows across Spaces.
- Spectacle: the original project.

## For you
A direct win on a Mac with notebooks and terminals side by side, at no cost.
