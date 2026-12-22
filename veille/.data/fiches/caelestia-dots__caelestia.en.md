# caelestia-dots/caelestia

> **Configuration files for a themed Hyprland desktop**, for Arch Linux users.

## The problem
Configuring a consistent Hyprland desktop, application by application, takes a lot of time.

## What it actually does
The CLI installs the files according to `manifest.toml`.
The Hyprland configuration in Lua starts from `hyprland.lua` and `variables.lua`.
fish, foot, nvim, zed, firefox and vscode get the same theme; customizations go in `~/.config/caelestia/`.

## How it is wired
```mermaid
flowchart TD
  MAN["manifest.toml"] --> HL["hypr/hyprland.lua"]
  MAN --> FISH["fish/config.fish"]
  MAN --> FOOT["foot/foot.ini"]
  HL --> VAR["variables.lua"]
  HL --> KEY["keybinds.lua"]
  KEY --> UTL["functions.lua"]
```

## Trying it
```sh
paru -S caelestia-cli
caelestia install
```

## Cost and gotchas
Intended for Arch Linux; no login manager provided.
Do not modify `~/.config/hypr/`, or you risk conflicts on updates. The old `install.fish` has been removed.

## What it is not
Neither the shell nor the CLI, which live in separate repositories.
It is not a distribution.

## Alternatives
caelestia-dots/shell: for the desktop interface alone.
caelestia-dots/cli: for the installation and theming tool.

## For you
Desktop customization unrelated to data; only look at it for your own comfort on Arch.
