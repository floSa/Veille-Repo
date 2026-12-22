# HyDE-Project/HyDE

> **Installation scripts** for a complete, themed Hyprland desktop on Arch Linux.

## The problem
Configuring Hyprland, bar, launcher, GTK and Qt themes by hand takes hours.

## What it actually does
install.sh installs the listed packages, copies the configurations and sets up SDDM and GRUB.
Detects NVIDIA cards and installs the DKMS driver.
Backs up replaced files to ~/.config/cfg_backups.
Themes can be added via themepatcher.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur Arch"] --> I["Scripts/install.sh"]
  I --> P["pkg_core.lst, pkg_extra.lst"]
  I --> R["restore_cfg.sh"]
  R --> C["Configs/"]
  C --> B["cfg_backups"]
  T["themepatcher.sh"] --> C
```

## Trying it
```bash
sudo pacman -S --needed git base-devel
git clone --depth 1 https://github.com/HyDE-Project/HyDE ~/HyDE
cd ~/HyDE/Scripts
./install.sh
```

## Cost and gotchas
Modifies GRUB or systemd-boot, SDDM and pacman.conf: create a restore point.
Updating with git reset --hard wipes local changes to the repository.

## What it is not
Not a distribution nor a standalone package: it conflicts with an existing desktop.
On NixOS, use the separate Hydenix project.

## Alternatives
Hydenix: for NixOS.

## For you
Skip it: Linux desktop cosmetics, with no effect on your data work and risky on a production machine.
