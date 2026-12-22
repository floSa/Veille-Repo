# YaLTeR/niri

> **Wayland compositor** that arranges windows in scrolling columns, for Linux users.

## The problem
Classic tiling managers resize everything with each new window.
The layout is quickly lost.

## What it actually does
Windows sit on an infinite horizontal strip, separate for each screen.
Dynamic vertical workspaces, overview, built-in screenshot, screen sharing.
Tabs, gestures, animations with shaders, hot-reloaded configuration.
Xwayland goes through xwayland-satellite.

## How it is wired
```mermaid
flowchart TD
  I["input/mod.rs"] --> N["niri.rs"]
  C["Clients Wayland"] --> H["handlers/mod.rs"]
  H --> N
  N --> L["layout/mod.rs"]
  L --> S["scrolling.rs"]
  N --> B["backend/mod.rs"]
  CF["niri-config"] --> N
```

## Trying it
No command documented in the README, which points to the Getting Started page.

## Cost and gotchas
It is not a full desktop: plan for a bar and a shell such as DankMaterialShell or Noctalia.
No touchscreen gestures for now.

## What it is not
Not a desktop environment, and nothing for Windows or macOS.
Nothing to do with WSL as described in this README.

## Alternatives
- PaperWM: the same principle on top of GNOME Shell.
- karousel: the equivalent on KDE.
- Hyprland: offers a built-in scrolling mode.

## For you
Skip it for data work: it is a Linux desktop preference, with no effect on your projects.
