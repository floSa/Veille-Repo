# w3c/wai-website

> **Source of the W3C's accessibility site**, for those who write or fix its content.

## The problem
Accessibility resources must be published, reviewed and corrected by many people.

## What it actually does
Generates the site with Jekyll from Markdown in `pages/` and `collections/`.
Feeds the templates with YAML data and a Ruby plugin.
Deploys and previews through Netlify.

## How it is wired
```mermaid
flowchart TD
  PAGES["pages/"] --> LAY["_layouts"]
  COLL["collections/"] --> LAY
  LAY --> INC["_includes"]
  DATA["_data/standards.yml"] --> INC
  PLUG["_plugins/minutes-plugin.rb"] --> DATA
  CFG["_config.yml"] --> NET["netlify.toml"]
```

## Trying it
```bash
bundle install
git submodule update --init --recursive
bundle exec jekyll serve
```

## Cost and gotchas
Ruby 3.4.8 or newer and Bundler; theme and plugin come from separate gems.
Check the license before reusing the content.

## What it is not
Not an accessibility audit tool.
It is the content and build of a website.

## Alternatives
None cited in the README.

## For you
Skip: the published site is enough to consult the guidelines, the repository is only for contributing.
