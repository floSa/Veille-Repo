# FeralInteractive/gamemode

> **Linux daemon** that temporarily applies system optimisations when a game asks for them.

## The problem
The power-saving CPU governors of Intel and AMD degrade gaming performance.
Switching the settings by hand is tedious.

## What it actually does
Adjusts CPU governor, I/O and process priorities, GPU performance mode, core parking, screensaver inhibition and scripts.
The game loads a library that contacts the daemon; configuration comes from gamemode.ini.

## How it is wired
```mermaid
flowchart TD
  R["gamemoderun"] --> L["client_loader.c"]
  L --> D["gamemode-dbus.c"]
  D --> C["gamemode-context.c"]
  INI["gamemode.ini"] --> CF["gamemode-config.c"]
  CF --> C
  C --> CPU["cpugovctl.c"]
  C --> GPU["gpuclockctl.c"]
```

## Trying it
```bash
git clone https://github.com/FeralInteractive/gamemode.git
cd gamemode
git checkout 1.8.2
./bootstrap.sh
gamemoded -t
```

## Cost and gotchas
Free; packages exist on many distributions. Depends on systemd and meson.
GPU settings are ignored in configuration files from the current or user directory.

## What it is not
Not a miracle accelerator or a Windows tool.
The authors originally presented it as a stopgap solution.

## Alternatives
not documented in the README.

## For you
Skip: designed for gaming; for training on a Linux workstation, setting the governor directly is usually enough.
