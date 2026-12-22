# typora/theme.typora.io

> **Directory** of themes for the Typora Markdown editor, for its users and theme creators.

## The problem
Themes are scattered across their authors' sites and hard to compare.

## What it actually does
A Jekyll site listing themes with thumbnails.
A contribution adds an entry in `_posts` and a 250x200 image, then a pull request.

## How it is wired
```mermaid
flowchart TD
  CF["_config.yml"] --> LH["_layouts/home.html"]
  PT["_posts/theme"] --> LT["_layouts/theme.html"]
  MD["media/thumbnails"] --> LT
  LT --> LH
  PD["_posts/doc"] --> LP["_layouts/post.html"]
```

## Trying it
No documented command.

## Cost and gotchas
Free. The README cites a GNU licence but the catalogue detects none: check with the authors.

## What it is not
Neither the Typora editor nor a theme in itself.

## Alternatives
Not documented.

## For you
Skip: only useful for changing how Typora looks.
