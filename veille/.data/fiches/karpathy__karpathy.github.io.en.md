# karpathy/karpathy.github.io

> **Source of Andrej Karpathy's personal blog**, built with Jekyll.

## The problem
The author was fleeing a heavy, slow WordPress that locked in his content.

## What it actually does
Markdown articles, including a tutorial on neural networks (`nntutorial.md`), are rendered by Jekyll into pages with a syndication feed.

## How it is wired
```mermaid
flowchart TD
  A["_posts"] --> B["Jekyll"]
  C["about.md"] --> B
  D["nntutorial.md"] --> B
  B --> E["index.html"]
  B --> F["feed.xml"]
  G["_layouts"] --> B
```

## Trying it
No documented command.

## Cost and gotchas
No cost to read. Without a licence, neither the text nor the code is reusable by default.

## What it is not
Not a ready-to-use theme nor a library. The articles are read on the published site.

## Alternatives
None cited in the README.

## For you
Watch it: for the author's deep learning articles, not for the site's code, which brings nothing.
