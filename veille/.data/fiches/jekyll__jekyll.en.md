# jekyll/jekyll

> **A static site generator from Markdown and Liquid templates.**

## The problem
A CMS with a database is heavy for a blog or documentation.

## What it actually does
It reads content, data and templates, converts Markdown, applies Liquid and writes a complete site.
A local server serves the result with reload.
Extensions add tags and generators; it is the engine of GitHub Pages.

## How it is wired
```mermaid
flowchart TD
  CLI["exe/jekyll"] --> CONF["configuration.rb"]
  CONF --> PL["plugin_manager.rb"]
  PL --> RD["readers/"]
  RD --> CV["converters/markdown.rb"]
  CV --> LQ["liquid_renderer.rb"]
  LQ --> PUB["publisher.rb"]
```

## Trying it
No command documented in the README: it refers to installing the gem.

## Cost and gotchas
Free. You need a Ruby and RubyGems environment.

## What it is not
Not a CMS with an admin interface, nor an application server: the output is static HTML.

## Alternatives
None named in the README.

## For you
Skip: a documentation generator in Python fits a data project better, unless you already maintain a GitHub Pages site.
