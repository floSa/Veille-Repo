# Astromations/Hazy

> **Translucent theme** for the Spotify client, applied with Spicetify.

## The problem
Spotify's appearance is not natively customizable.

## What it actually does
Injects a translucent style with custom backgrounds or the album art.
A module variant exists for Spicetify v3 in beta.

## How it is wired
```mermaid
flowchart TD
  IS["install.sh"] --> UC["user.css"]
  IP["install.ps1"] --> UC
  UC --> CI["color.ini"]
  UC --> TJ["theme.js"]
  I3["install-v3.sh"] --> MF["manifest.json"]
```

## Trying it
```bash
curl -fsSL https://raw.githubusercontent.com/Astromations/Hazy/main/install.sh | sh
spicetify config current_theme Hazy
spicetify apply
```

## Cost and gotchas
Free; Spotify and Spicetify required. A Spotify update may break the theme, and the `curl | sh` script should be read over first.

## What it is not
Not an official Spotify feature.

## Alternatives
- None offered; the theme is based on DynamicDefault and Bloom.

## For you
Skip: pure decoration.
