# kaankiziltug/logo-design-skill

> Agent skill that designs logos in SVG, from the brief to the brand files.

## The problem
An agent delivers generic logos, with no method nor check of legibility or construction.

## What it actually does
The skill follows a path: brief, search in a library of more than 1,400 classified SVG logos, concepts (3 built in SVG), tests, then a stop point where the user chooses before the kit is produced. Dependency-free Python scripts audit an SVG, build test sheets (16 px, single color, inverted), export favicons and app icons. The audit scores production quality out of 100.

## How it is wired
```mermaid
flowchart LR
  A["Brief"] --> B["Recherche dans la bibliothèque"]
  B --> C["Concepts SVG"]
  C --> D["Tests : audit, 16 px, une couleur"]
  D --> E{"Point d'arrêt"}
  E --> F["Kit : couleurs, icônes, guide"]
```

## Trying it
```bash
/plugin marketplace add kaankiziltug/logo-design-skill
/plugin install logo-design@logo-design-skill
python3 scripts/svg_audit.py my-logo.svg
```

## Cost and gotchas
Free, Python 3.8 or later. PNG export requires an engine: cairosvg, rsvg-convert, Inkscape, a Chromium browser or macOS Quick Look. Better with a model that can read images.

## What it is not
Not a logo copier: the library is for studying and avoiding resemblances. No legal trademark check.

## Alternatives
No alternative named in the README.

## For you
Ignore: visual identity and logos, unrelated to data, AI or MLOps work, unless you have an occasional branding need for a project.
