# mylinuxforwork/dotfiles

> **Ready-to-use Hyprland configuration** for Arch, Fedora, Ubuntu and openSUSE Tumbleweed.

## The problem
Setting up a tiling desktop under Wayland requires configuring the bar, launcher, notifications and themes yourself.

## What it actually does
Installs a Hyprland desktop with Quickshell, Waybar, Rofi, Kitty and SwayNC.
Generates an adaptive color theme from the wallpaper with Matugen.
Adds utility scripts, sleep and locking.
Offers a stable version, a rolling version and a live ISO.

## How it is wired
```mermaid
flowchart TD
  INS["hyprland-dotfiles.dotinst"] --> SET["setup profils"]
  HYP["hyprland.lua"] --> QS["Quickshell shell.qml"]
  HYP --> WB["waybar"]
  WALL["ml4w-wallpaper"] --> MAT["matugen config.toml"]
  MAT --> TPL["templates"]
  TPL --> COL["colors"]
```

## Trying it
```bash
bash <(curl -s https://ml4w.com/os/stable)
bash <(curl -s https://ml4w.com/os/rolling)
```

## Cost and gotchas
The remote script modifies your session: read its contents first, or test with the ISO in a virtual machine. Installation to disk from the ISO is in beta.

## What it is not
It is not a complete distribution in the classic sense nor a neutral configuration: the author's choices prevail.

## Alternatives
- JaKooLit/Hyprland-Dots: another Hyprland configuration, cited as inspiration.
- prasanthrangan/hyprdots: another Hyprland base cited as inspiration.

## For you
Ignore for professional purposes: Linux workstation comfort only, with no effect on your data or AI projects.
