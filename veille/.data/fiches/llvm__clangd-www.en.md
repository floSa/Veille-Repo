# llvm/clangd-www

> **Sources of the clangd.llvm.org site**, for users and contributors of the C++ language server.

## The problem
Installing clangd and its features must be documented somewhere editable.
Otherwise the guides drift apart from one editor to another.

## What it actually does
Jekyll site published by GitHub Pages on every push.
Pages on installation, features and design, including indexing and threads.
Navigation is defined in navigation.yml.

## How it is wired
```mermaid
flowchart TD
  CONF["_config.yml"] --> LAY["_layouts/default.html"]
  NAV["_data/navigation.yml"] --> LAY
  LAY --> INS["installation.md"]
  LAY --> FEA["features.md"]
  LAY --> DIDX["design/indexing.md"]
```

## Trying it
```bash
apt-get install rubygems ruby-dev # or similar
gem install github-pages
jekyll serve
```

## Cost and gotchas
Ruby needed only to preview the layout; GitHub's Markdown preview is enough otherwise.

## What it is not
It is not the clangd code.
It is not a template to reuse.

## Alternatives
No alternative named in the README.

## For you
Skip it: useful only for fixing the clangd documentation, outside the data and ML field.
