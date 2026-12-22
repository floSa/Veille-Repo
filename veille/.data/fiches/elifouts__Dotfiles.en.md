# elifouts/Dotfiles

> Personal Arch Linux and Hyprland configuration with Quickshell bar and panels.

## The problem
Setting up a consistent Hyprland desktop requires assembling bar, launcher, lock screen and theme piece by piece.

## What it actually does
It provides styles, desktop or laptop variants and profiles: launcher, welcome screen, settings panel, media player, wallpapers whose colors are propagated by Pywal. Neovim, Starship and Firefox configurations round it out. A script installs everything or just a bar.

## How it is wired
```mermaid
flowchart TD
  INST["install.sh"] --> HL["hyprland.lua"]
  HL --> ST["Modern/base/style.lua"]
  HL --> SES["session.sh"]
  SES --> QS["quickshell/shell.qml"]
  QS --> SH["Modern/Shell.qml"]
  COL["color-apply.sh"] --> WAL[".config/wal/templates"]
```

## Trying it
```bash
cd && git clone --depth 1 https://github.com/elifouts/Dotfiles.git
cd ~/Dotfiles/InstallScripts
chmod +x install.sh
./install.sh
```

## Cost and gotchas
Free, GPL-3.0. Arch Linux and Hyprland required. The script offers to back up `~/.config` before replacing; read the script before running it.

## What it is not
It is not a portable distribution: it is the author's configuration, designed for Pywal.

## Alternatives
None named in the README.

## For you
Skip it unless you are into Hyprland ricing: nothing for data work.
