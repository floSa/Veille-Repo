# vinceliuice/WhiteSur-gtk-theme

> **GTK theme** imitating macOS, for Linux desktops.

## The problem
Getting a macOS look on Linux requires tweaking many components.

## What it actually does
install.sh installs the theme with colour, opacity and style variants.
tweaks.sh handles GDM, Firefox, Flatpak and Dash to Dock.
An option overwrites the gtk-4.0 configuration for libadwaita applications.

## How it is wired
```mermaid
flowchart TD
  I["install.sh"] --> L["libs/"]
  I --> S["src/sass"]
  S --> T["Thèmes compilés"]
  A["src/assets"] --> T
  W["tweaks.sh"] --> O["src/other"]
```

## Trying it
```bash
git clone https://github.com/vinceliuice/WhiteSur-gtk-theme.git --depth=1
./install.sh
./install.sh -r
```

## Cost and gotchas
Free. GDM settings require sudo.
Libadwaita: a fixed theme, which no longer follows dark mode.

## What it is not
Not a desktop environment or an icon set (separate repository).

## Alternatives
None named in the README.

## For you
Skip: workstation cosmetics, with no effect on work.
