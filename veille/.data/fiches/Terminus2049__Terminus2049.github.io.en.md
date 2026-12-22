# Terminus2049/Terminus2049.github.io

> **Archive of censored Chinese articles**, published as a Jekyll blog, for readers and researchers.

## The problem
WeChat or Weibo articles disappear after censorship.

## What it actually does
Keeps deleted articles in Markdown and generates a site with categories, Atom feeds and a search index.
The diagram reports 614 articles.
Mirror sites are announced; contributions are used to save 404 pages.

## How it is wired
```mermaid
flowchart TD
  POSTS["_posts"] --> LAY["_layouts"]
  CFG["_config.yml"] --> LAY
  LAY --> INC["_includes"]
  POSTS --> ATOM["atom.xml"]
  POSTS --> SEARCH["search.json"]
  POSTS --> IDX["index.html"]
```

## Trying it
```bash
gem install bundler jekyll
gem install jekyll-paginate jekyll-seo-tag jekyll-sitemap
git clone --depth=1 https://github.com/Terminus2049/Terminus2049.github.io.git
cd terminus2049.github.io
jekyll serve
```

## Cost and gotchas
Free. The MIT license covers the template; the articles remain their authors'. Ruby required for local preview.

## What it is not
Not a clean, rights-free dataset.
Covers only censored content, and the repository has not moved since 2023.

## Alternatives
No repository named; the README cites sites such as GreatFire or China Digital Times.

## For you
Keep in reserve for studying censorship in NLP, after checking the rights on the texts.
