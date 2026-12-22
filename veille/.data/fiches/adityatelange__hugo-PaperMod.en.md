# adityatelange/hugo-PaperMod

> **Responsive Hugo theme for blogs and personal sites, with no Node build chain.**

## The problem
Building a readable Hugo blog means writing templates, search, metadata and dark mode yourself.

## What it actually does
A theme with three home page modes, light and dark mode, multilingual support, client-side search via Fuse.js, Open Graph metadata, cover images, a table of contents and code block copying. Assets are processed by Hugo's built-in pipeline.

## How it is wired
```mermaid
flowchart TD
  H["Site Hugo"] --> L["layouts"]
  L --> S["single.html"]
  L --> LI["list.html"]
  H --> IDX["index.json"]
  SEA["search.html"] --> JS["fastsearch.js"]
  JS --> F["Fuse.js"]
```

## Trying it
No command documented in the README, which points to the installation guide in the wiki.

## Cost and gotchas
Free. Requires Hugo; hosting has to be arranged separately.

## What it is not
Not a CMS or a host. Not a structured technical documentation tool. It only works with Hugo.

## Alternatives
- hugo-paper: the theme PaperMod is derived from, more bare-bones.

## For you
A good choice for a static technical blog, with no Node to maintain; outside the data core.
