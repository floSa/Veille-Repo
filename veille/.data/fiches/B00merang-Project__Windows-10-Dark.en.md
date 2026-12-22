# B00merang-Project/Windows-10-Dark

> **GTK theme** imitating Windows 10's dark mode on a Linux desktop.

## The problem
People coming from Windows do not find their visual landmarks on Linux. Dressing each desktop component by hand takes a long time.

## What it actually does
`index.theme` declares the theme, with styles for GTK 2, 3 and 4, the GNOME and Cinnamon shells, and the Metacity, Xfwm4 and Openbox window frames.

## How it is wired
```mermaid
flowchart TD
  idx["index.theme"] --> g3["gtk-3.0/gtk.css"]
  idx --> g4["gtk-4.0/gtk.css"]
  idx --> gnome["gnome-shell.css"]
  idx --> cin["cinnamon.css"]
  idx --> xfwm["xfwm4/themerc"]
```

## Trying it
No command: download the `.zip` from the releases and extract it into `/home/USERNAME/.themes`.

## Cost and gotchas
Free, under GPL-3.0. Last push more than a year ago: compatibility with recent desktops is not documented.

## What it is not
It is not an icon set nor a complete transformation of the desktop: only the skin of windows and widgets.

## Alternatives
None named in the README.

## For you
Skip it: desktop cosmetics, with no effect on data or AI work.
