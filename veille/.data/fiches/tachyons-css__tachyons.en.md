# tachyons-css/tachyons

> **Lightweight utility CSS** to compose responsive interfaces directly in the HTML.

## The problem
Writing custom CSS produces redundant rules that break each other.

## What it actually does
Provides single-purpose classes: spacing, flexbox, colours, typography, grid.
About 14 KB, mobile first, 490 accessible colour combinations.
The modules in `src` are assembled with PostCSS.

## How it is wired
```mermaid
flowchart TD
  IDX["src/tachyons.css"] --> SP["_spacing.css"]
  IDX --> FX["_flexbox.css"]
  IDX --> CO["_colors.css"]
  PKG["package.json"] --> CSS["css/tachyons.css"]
  IDX --> CSS
  CSS --> HTML["HTML"]
```

## Trying it
```bash
git clone https://github.com/tachyons-css/tachyons.git
npm install
npm run build
```
Without a build, an unpkg CDN link to `tachyons.min.css` is enough.

## Cost and gotchas
Free. Node only to recompile.

## What it is not
Not a kit of interactive components or a JavaScript framework.

## Alternatives
No alternative named in the README.

## For you
Skip, as data demo interfaces rather go through tools that already handle styling.
