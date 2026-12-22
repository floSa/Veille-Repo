# typelevel/typelevel.github.com

> **Source of the site** typelevel.org, for contributors of the Scala Typelevel community.

## The problem
Publishing articles and announcements requires a site that can be maintained through contributions.

## What it actually does
`build.scala` converts Markdown to HTML with Laika, then the site is published on GitHub Pages.
Adds RSS feeds, Protosearch search and KaTeX rendering.

## How it is wired
```mermaid
flowchart TD
  B["build.scala"] --> BL["src/blog"]
  B --> P["src/projects"]
  BL --> T["blog.template.html"]
  P --> TP["src/templates"]
  T --> C["src/main.css"]
  TP --> C
```

## Trying it
```bash
scala build.scala -- serve
scala run build.scala -- serve --port 8080
```

## Cost and gotchas
Scala 3.5 and Java 21 or newer.
No license declared.

## What it is not
Not a reusable site generator nor a Typelevel library.

## Alternatives
Not documented.

## For you
Skip: community site content, useful only for publishing on it.
