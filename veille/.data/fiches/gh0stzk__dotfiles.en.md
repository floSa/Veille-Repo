# gh0stzk/dotfiles

> **Preconfigured bspwm environment** with eighteen themes, for Arch Linux users.

## The problem
Configuring a consistent window manager from scratch takes a lot of time.

## What it actually does
Installs bspwm with themes using hand-made palettes propagated to terminals, rofi, bars and neovim, a theme editor, animated wallpapers and a zsh configuration.

## How it is wired
```mermaid
flowchart TD
  I["RiceInstaller"] --> RC["bspwmrc"]
  K["sxhkdrc"] --> BIN["config/bspwm/bin"]
  BIN --> R["rices theme-config.bash"]
  R --> M["config/modules"]
  M --> RF["rofi-themes"]
  M --> B["bars"]
  M --> E["eww"]
```

## Trying it
```bash
curl -LO http://gh0stzk.github.io/dotfiles/RiceInstaller
chmod +x RiceInstaller
./RiceInstaller
```

## Cost and gotchas
Arch or derivatives with systemd. Designed for 1600x900 at 96 DPI. The script is downloaded over HTTP: read it before running.

## What it is not
Not a complete desktop environment nor a configuration portable outside Arch.

## Alternatives
No alternative named in the README.

## For you
Skip it: desktop customization, and unusable under WSL or Ubuntu as it stands.
