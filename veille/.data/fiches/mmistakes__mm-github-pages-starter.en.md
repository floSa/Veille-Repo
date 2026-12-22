# mmistakes/mm-github-pages-starter

> **Jekyll site template** with the Minimal Mistakes theme, ready for GitHub Pages.

## The problem
Configuring a Jekyll blog with pagination, archives and search from scratch takes time.

## What it actually does
Provides example posts and pages, navigation, author sidebar, archives by year, category and tag, 404 page and search.
The theme is loaded remotely.

## How it is wired
```mermaid
flowchart TD
  GF["Gemfile"] --> CF["_config.yml"]
  CF --> NV["navigation.yml"]
  CF --> IX["index.html"]
  PO["_posts"] --> IX
  PO --> AR["pages d'archives"]
```

## Trying it
No documented command: "Use this template" button then replace the content.

## Cost and gotchas
Free with a GitHub account. Last push in 2024.

## What it is not
Not the theme itself, only a starting point.

## Alternatives
- Minimal Mistakes: the theme, to be installed directly in an existing site.

## For you
Ignore: only useful if you want to set up a technical blog quickly, and the repository has not moved in a long time.
