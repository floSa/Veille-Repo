# github/develop.github.com

> **Former GitHub API documentation site**, abandoned and replaced by developer.github.com.

## The problem
It documented the API in its early days; its content is no longer current.

## What it actually does
Each API page is a Markdown article in _posts/.
Jekyll applies a layout with shared styles and scripts.
rake builds and serves the site locally.

## How it is wired
```mermaid
flowchart TD
  rake["Rakefile"] --> cfg["_config.yml"]
  cfg --> lay["_layouts/default.html"]
  p1["_posts/"] --> lay
  lay --> idx["index.html"]
  lay --> js["shared/js"]
```

## Trying it
```bash
gem install jekyll rake
rake
```

## Cost and gotchas
Ruby required. Repository archived, last push in 2017.

## What it is not
It is not the current API documentation.
It is no longer supported by GitHub.

## Alternatives
No alternative repository named in the README.

## For you
Skip: outdated documentation that would mislead you about the current API.
