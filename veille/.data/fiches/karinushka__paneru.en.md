# karinushka/paneru

> **macOS window manager** on a scrolling strip, for keyboard and trackpad users.

## The problem
Tiling managers resize windows every time one opens, which is painful on a small or very large screen.

## What it actually does
Arranges windows on a strip that extends infinitely to the right, one per screen: opening a window does not resize the others.
Configuration in TOML or Lua, hot-reloaded, session restore at startup.
Commands and JSON state accessible from the command line, for scripts and status bars.

## How it is wired
```mermaid
flowchart TD
  cl["client.rs"] --> cm["commands.rs"]
  cf["config.rs"] --> lu["lua/api.rs"]
  cm --> ec["ecs/"]
  lu --> ec
  ec --> pf["platform/"]
  cm --> ty["types/"]
```

## Trying it
```bash
brew install paneru
paneru install
paneru start
paneru send-cmd window focus east
paneru query state --json
```

## Cost and gotchas
Free, MIT. Accessibility permission mandatory; enable "Displays have separate spaces".
Several screens side by side cause problems: arrange them one above the other. Uses undocumented macOS functions.

## What it is not
Not a manager for Linux or Windows. Virtual workspaces are experimental.
A thin strip of off-screen windows remains visible.

## Alternatives
- YaLTeR/niri: same model on Wayland, under Linux.
- mogenson/PaperWM.spoon: scrolling via Hammerspoon.
- koekeishiya/yabai: a more conventional macOS manager.

## For you
Skip for data / AI: a macOS desktop comfort, worth trying only if you live in multiple windows.
