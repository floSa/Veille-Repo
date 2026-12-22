# sameerasw/my-internet

> Per-site **CSS stylesheets** for the Zen browser, with transparency and fewer distractions.

## The problem
Sites impose their own look, which doesn't suit a transparent browser.

## What it actually does
Provides one CSS file per site, which adds transparency, removes distractions and adds a few features.
A script regenerates the `styles.json` catalogue.

## How it is wired
```mermaid
flowchart TD
  sites["websites/*.css"] --> upd["update-styles-json.mjs"]
  map["css-mapping.json"] --> upd
  upd --> styles["styles.json"]
  styles --> user["Zen Browser"]
  ff["firefox/userChrome.css"] --> user
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. Themes can break when a site changes; the number of open issues is high.

## What it is not
Not an ad-blocking extension.
The README is very short and points elsewhere for setup.

## Alternatives
- None cited in the README.

## For you
Skip: visual browser customization, unrelated to data or AI.
