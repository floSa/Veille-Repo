# refact0r/midnight-discord

> **Dark, customizable theme** for Discord, to load in a client that accepts CSS themes.

## The problem
Discord's default appearance cannot be fine-tuned.

## What it actually does
A modular CSS stylesheet, assembled from `src/` by a development script.
Variants (flavors) are variable presets, and the compiled CSS is hosted on GitHub Pages.
You adjust the variables in quickCSS.

## How it is wired
```mermaid
flowchart TD
  src["src/ modules CSS"] --> dev["scripts/dev.js"]
  dev --> build["build/midnight.css"]
  themes["themes/midnight.theme.css"] --> client["Client Discord"]
  flav["themes/flavors/"] --> client
  build --> pages["GitHub Pages"]
  pages --> client
```

## Trying it
No command documented: add `https://refact0r.github.io/midnight-discord/build/midnight.css` to the theme links.

## Cost and gotchas
Free. You need a client that loads themes, which the official client does not, and this may violate Discord's terms.

## What it is not
It is neither a client nor a plugin: only CSS.

## Alternatives
No alternative named in the README.

## For you
Skip it: visual customization with no use in data or AI.
