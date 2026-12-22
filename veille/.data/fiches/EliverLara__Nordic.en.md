# EliverLara/Nordic

> **GTK theme** in the colours of the Nord palette, for Linux desktops.

## The problem
Default themes do not offer a consistent dark look in the Nord palette.

## What it actually does
Theme for GTK 3.20 and later, written in SCSS and compiled with Gulp.
Also covers GTK 4, GNOME Shell, Cinnamon, KDE and Xfce according to the code.

## How it is wired
```mermaid
flowchart TD
  G3["gtk-3.0 scss"] --> GU["Gulpfile.js"]
  G4["gtk-4.0 scss"] --> GU
  GS["gnome-shell.scss"] --> GU
  CIN["cinnamon.scss"] --> GU
  GU --> CSS["gtk.css"]
  CSS --> IDX["index.theme"]
  KDE["kde/"] --> IDX
```

## Trying it
```bash
gsettings set org.gnome.desktop.interface gtk-theme "Nordic"
gsettings set org.gnome.desktop.wm.preferences theme "Nordic"
```

## Cost and gotchas
Free. First extract the archive into `~/.themes/` or `/usr/share/themes/`.

## What it is not
It is not a software tool, only appearance. GPL-3.0 licence.

## Alternatives
None named in the README.

## For you
Skip it, as it is purely aesthetic and has no effect on your work.
