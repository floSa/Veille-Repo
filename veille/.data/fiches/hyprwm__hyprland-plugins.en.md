# hyprwm/hyprland-plugins

> **Official extensions for the Hyprland compositor**, to customize windows on Linux.

## The problem
Some visual features, such as title bars, are not in the base compositor.

## What it actually does
C++ plugins: additional borders, title bars, focus highlighting, resolution fix for CS:GO with Vulkan.

## How it is wired
```mermaid
flowchart TD
  H["hyprpm.toml"] --> C["CMakeLists.txt"]
  F["flake.nix"] --> C
  C --> B["hyprbars/main.cpp"]
  C --> O["borders-plus-plus/main.cpp"]
  C --> FO["hyprfocus/main.cpp"]
  B --> BD["barDeco.cpp"]
```

## Trying it
```bash
hyprpm update
hyprpm add https://github.com/hyprwm/hyprland-plugins
hyprpm enable <plugin-name>
```

## Cost and gotchas
You need Hyprland. Only installation through `hyprpm` is officially supported; the latest commits require `hyprland-git`, otherwise version errors.

## What it is not
Not usable with another graphical environment. The README lists four plugins but its Nix example cites `hyprexpo`, absent from the list.

## Alternatives
No alternative named in the README.

## For you
Ignore: desktop customization, with no effect on data work.
