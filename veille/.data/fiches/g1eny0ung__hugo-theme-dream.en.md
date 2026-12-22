# g1eny0ung/hugo-theme-dream

> Hugo theme with a masonry grid of posts, for understated personal blogs.

## The problem
Creating a polished blog layout from scratch takes time.

## What it actually does
Displays posts as a masonry grid and offers a flippable "About" page.
Handles light, dark and Zen modes, focused on reading.
Tailwind compiles the styles; Nextra documentation accompanies the theme.

## How it is wired
```mermaid
flowchart TD
  CONF["config.toml"] --> BASE["layouts/_default/baseof.html"]
  BASE --> IDX["layouts/index.html"]
  BASE --> PART["layouts/partials"]
  TW["tailwind.config.js"] --> CSS["src/input.css"]
  CSS --> BASE
  JS["src/js/main.js"] --> BASE
```

## Trying it
No command documented in the README; see the linked documentation.

## Cost and gotchas
Hugo to install. The current version is v3: v2 sites must follow the v2 branch and docs.

## What it is not
It is neither a site generator nor a hosting service.

## Alternatives
No alternative named in the README.

## For you
Skip it: a blog theme, useful only if you set up a technical blog with Hugo.
