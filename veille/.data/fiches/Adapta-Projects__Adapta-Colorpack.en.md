# Adapta-Projects/Adapta-Colorpack

> **Colour variants** of the Adapta theme for GTK 3 and GNOME Shell desktops.

## The problem
The Adapta theme does not offer every colour one might want.

## What it actually does
Provides light and dark CSS stylesheets for GTK 3 and GNOME Shell.
Scripts render the icons listed in `assets.txt`.
The README announces a new version based on Materia.

## How it is wired
```mermaid
flowchart TD
  A["src/icons/assets.txt"] --> R["render-assets.sh"]
  R --> S["render-asset.sh"]
  S --> I["icônes rendues"]
  L["gtk-light.css"] --> T["thème GTK3 et GNOME Shell"]
  D["gtk-dark.css"] --> T
  I --> T
```

## Trying it
No command documented.

## Cost and gotchas
Archived repository, with no update since 2021: compatibility with a recent GNOME is not guaranteed.

## What it is not
Not a complete theme that is documented or maintained.

## Alternatives
Not documented.

## For you
Skip: an abandoned desktop theme, unrelated to your work.
