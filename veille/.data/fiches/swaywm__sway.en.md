# swaywm/sway

> **Tiling Wayland compositor**, i3-compatible, for Linux users who drive with the keyboard.

## The problem
Users of i3, which is tied to X11, have no direct equivalent under Wayland.

## What it actually does
Manages windows, workspaces and containers, and reads an i3 configuration file as is.
Handles keyboard and mouse; `swaymsg`, `swaybar` and `swaynag` communicate over IPC.

## How it is wired
```mermaid
flowchart TD
  MN["sway/main.c"] --> CFG["sway/config.c"]
  MN --> SV["sway/server.c"]
  SV --> TREE["sway/tree"]
  SV --> IN["sway/input"]
  SV --> IPC["ipc-server.c"]
  MSG["swaymsg/main.c"] --> IPC
  BAR["swaybar/bar.c"] --> IPC
```

## Trying it
```bash
meson setup build/
ninja -C build/
sudo ninja -C build/ install
```

## Cost and gotchas
Free, MIT. You need wlroots and other dependencies; prefer the distribution's package.

## What it is not
Not a full desktop environment.
Not usable under X11.

## Alternatives
- i3: the original model, if you stay on X11.

## For you
Skip for your job, as it is a desktop comfort choice with no effect on your pipelines.
