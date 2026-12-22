# Fabito02/ChromaLeon

> **GNOME Shell extension** that adapts desktop colours to the wallpaper.

## The problem
GNOME's accent colours do not follow the wallpaper, nor are they applied consistently everywhere.

## What it actually does
Extracts the colour from the wallpaper and applies it to the Shell, to GTK 3 and 4 applications and to Flatpaks.
Also recolours folders and some icons, with custom CSS and a wallpaper picker.
`themeUtils.js` injects the colours into the templates in `templates/`.

## How it is wired
```mermaid
flowchart TD
  A["extension.js"] --> B["chromaleon.js"]
  B --> C["utils/colorUtils.js"]
  C --> D["utils/themeUtils.js"]
  D --> E["templates/gtk et shell"]
  B --> F["utils/recolorUtils.js"]
  G["prefs.js"] --> H["schemas gschema.xml"]
  H --> A
```

## Trying it
```bash
git clone https://github.com/Fabito02/ChromaLeon
mv ChromaLeon ~/.local/share/gnome-shell/extensions/user-accent-colors@fabito02
glib-compile-schemas ~/.local/share/gnome-shell/extensions/user-accent-colors@fabito02/schemas/
gnome-extensions enable user-accent-colors@fabito02
```

## Cost and gotchas
Free. Direct conflict with the User Theme extension, which must be disabled.
A Shell restart, or logging in again under Wayland, is required.

## What it is not
It is not a complete theme nor compatible with every theme: it is designed for Adwaita.
Extended compatibility requires the ChromaLeon Preload repository.

## Alternatives
No alternative suggested in the README.

## For you
Skip professionally, as it is Linux desktop comfort, with no data or AI contribution.
