# lscambo13/ElegantFin

> **CSS theme for Jellyfin**, for those who want to modernise their media server without code.

## The problem
Jellyfin's default interface looks dated and cluttered on some screens.

## What it actually does
Restyles desktop, mobile and TV screens with a single CSS import line.
Variables let you adjust rounding, bars, buttons and labels.
Optional modules cover a Media Bar plugin and custom covers.

## How it is wired
```mermaid
flowchart TD
  NI["ElegantFin-theme-nightly.css"] --> VR["ElegantFin-theme-v26.09.05.css"]
  PJ["package.json"] --> PC["postcss.config.js"]
  PC --> MN["build-latest-minified.css"]
  VR --> MN
  MN --> JF["Serveur Jellyfin"]
```

## Trying it
No command: paste this line into Jellyfin's custom CSS field.
```css
@import url("https://cdn.jsdelivr.net/gh/lscambo13/ElegantFin@main/Theme/ElegantFin-jellyfin-theme-build-latest-minified.css");
```

## Cost and gotchas
The CSS comes from a third-party CDN and follows the main branch. On Jellyfin v12, only the legacy display mode is fully supported.

## What it is not
Not a plugin or a server: only styling.
The admin dashboard theme is not supported.

## Alternatives
No alternative named in the README.

## For you
Skip it: skinning a personal media server, unrelated to data or AI.
