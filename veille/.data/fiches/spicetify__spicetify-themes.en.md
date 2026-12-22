# spicetify/spicetify-themes

> **Collection of themes** to customise Spotify's interface through the Spicetify tool.

## The problem
The Spotify client offers no advanced visual customisation.
Writing a theme from scratch assumes knowing its CSS structure.

## What it actually does
Provides one folder per theme, with color.ini and user.css, sometimes a theme.js and install scripts.
You copy the folders into the Spicetify configuration then choose the theme and colour scheme.
The _Extra folder adds other tweaks.

## How it is wired
```mermaid
flowchart TD
  R["spicetify-themes"] -->|git clone| L["Clone local"]
  L -->|cp| T["Dossier Themes de Spicetify"]
  U["Utilisateur"] -->|spicetify config| C["spicetify-cli"]
  T --> C
  C -->|injection CSS/JS| S["Spotify Desktop"]
```

## Trying it
```bash
git clone --depth=1 https://github.com/spicetify/spicetify-themes.git
cd spicetify-themes
cp -r * ~/.config/spicetify/Themes
spicetify config current_theme THEME_NAME
```

## Cost and gotchas
Free, but requires Spicetify and the latest version of Spotify.
Spotify versions with ad blocking are not supported; Dribbblish and Turntable have their own procedure.

## What it is not
It is not the Spicetify tool itself, only graphic resources.
A Spotify update can break a theme.

## Alternatives
Not documented in the README.

## For you
Skip: purely cosmetic customisation, with no value for data or AI work.
