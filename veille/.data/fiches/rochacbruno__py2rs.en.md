# rochacbruno/py2rs

> **Cheat sheet** for Python developers learning Rust, published online with mdBook.

## The problem
Someone used to Python looks for the Rust equivalent of their habits and has trouble finding it in general documentation.

## What it actually does
Presents a reference guide in chapters.
According to the code, chapter 13 compares recipes, including a web application, backed by a small Cargo project.
Read online at rochacbruno.github.io/py2rs.

## How it is wired
```mermaid
flowchart TD
  A["book/book.toml"] --> B["book/src/SUMMARY.md"]
  B --> E["chapter-1"]
  B --> G["chapter-14"]
  B --> H["chapter-13/hello-world.md"]
  H --> J["examples/src/main.rs"]
```

## Trying it
No command documented. Read the book online.

## Cost and gotchas
Free. AGPL-3.0 license: be careful when reusing excerpts in a project.
Very short README: the depth and freshness of the content cannot be verified.

## What it is not
Not a complete Rust course nor an official reference.

## Alternatives
- py2go (353.solutions): the source of inspiration, for Go.

## For you
Worth watching: a quick bridge if you need to write Rust extensions for Python data code, to be complemented with real documentation.
