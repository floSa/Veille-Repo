# khaneliman/dotfiles

> **Personal configuration files for Linux, macOS and Windows, frozen and archived.**

## The problem
Reconfiguring several machines by hand takes time.
These files primarily serve their author's needs.

## What it actually does
Configurations for Hyprland, AwesomeWM, Gnome, yabai and Komorebi under `dots/`.
`install.sh` or `install.bat` detect the system and copy the chosen configurations.
Personal data is masked or encrypted with Git-Crypt.

## How it is wired
```mermaid
flowchart TD
  SH["install.sh"] --> SHR["scripts/shared.sh"]
  BAT["install.bat"] --> OS["scripts/os"]
  SHR --> OS
  OS --> DE["scripts/desktop-environment"]
  DE --> LIN["dots/linux"]
  OS --> MAC["dots/macos"]
  OS --> WIN["dots/windows"]
```

## Trying it
```bash
git clone --recurse-submodules https://github.com/khaneliman/dotfiles.git ~/.config/.dotfiles
./install.sh
```

## Cost and gotchas
The scripts write into your configuration: read them and back up first. No declared license.

## What it is not
It is not a turnkey reusable tool.
The author has moved to a Nix repository, KhaneliNix.

## Alternatives
KhaneliNix: the Nix configuration that replaces this repository.

## For you
Skip it: archived repository, at best a source of configuration ideas.
