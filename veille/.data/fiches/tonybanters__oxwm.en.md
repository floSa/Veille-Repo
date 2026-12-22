# tonybanters/oxwm

> X11 window **manager** in Zig, inspired by dwm, configurable in Lua.

## The problem
dwm requires modifying the code and recompiling for every setting.
OXWM replaces this with a hot-reloaded Lua file.

## What it actually does
Master/stack, grid, monocle, scrolling and spiral tiling, with tags and multi-monitor.
Built-in status bar with blocks, chained keybindings, window rules.
Tag state survives restarts thanks to X11 properties.

## How it is wired
```mermaid
flowchart TD
  M["src/main.zig"] --> CFG["src/config/config.zig"]
  CFG --> LU["src/config/lua.zig"]
  XE["src/x11/events.zig"] --> HA["src/wm/handlers.zig"]
  HA --> AC["src/wm/actions.zig"]
  AC --> CL["src/client.zig"]
  CL --> LA["src/layouts"]
```

## Trying it
```sh
git clone https://github.com/tonybanters/oxwm
cd oxwm
zig build -Doptimize=ReleaseSmall --prefix /usr
oxwm --init
```

## Cost and gotchas
Free, but you need Zig and the X11 libraries at build time, except via nixpkgs or AUR.

## What it is not
Not a Wayland compositor: X11 only.
Not a full desktop environment; screenshots and launcher rely on maim and dmenu.

## Alternatives
Not documented in the README beyond dwm, cited as an inspiration.

## For you
Skip it for your job: it is a Linux desktop environment preference, with no effect on data or AI pipelines.
