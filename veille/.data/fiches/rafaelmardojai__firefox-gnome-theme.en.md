# rafaelmardojai/firefox-gnome-theme

> CSS theme that gives Firefox the look of GNOME Adwaita applications.

## The problem
Firefox looks out of place on a GNOME desktop. Adapting it by hand in `userChrome.css` is tedious.

## What it actually does
Scripts copy the CSS files and preferences into Firefox profiles, Flatpak and Snap included. `userChrome.css` imports the theme, split into variables, colors and interface areas. Options are enabled via boolean preferences in `about:config`.

## How it is wired
```mermaid
flowchart TD
  I2["auto-install.sh"] --> I1["install.sh"]
  I1 --> UC["userChrome.css"]
  I1 --> UJ["configuration/user.js"]
  UC --> T["theme/gnome-theme.css"]
  T --> V["theme/variables.css"]
  T --> P["theme/parts"]
```

## Trying it
```bash
git clone https://github.com/rafaelmardojai/firefox-gnome-theme.git
cd firefox-gnome-theme
./scripts/auto-install.sh
```

## Cost and gotchas
Free. The theme modifies the interface by means Firefox does not support; an update can break it.

## What it is not
It is not a theme from the add-ons store. Known flaws affect window corners and icon color.

## Alternatives
None named in the README.

## For you
Skip: pure Linux desktop styling, with no value for data or models.
