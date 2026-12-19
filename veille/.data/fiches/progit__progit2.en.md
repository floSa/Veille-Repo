# progit/progit2

> AsciiDoc sources of the free book Pro Git, second edition, for learning Git.

## The problem
Git is poorly learned through isolated commands: you need a complete, up-to-date reference book.

## What it actually does
Contains the book's text in AsciiDoc: `progit.asc` includes the chapters, which draw their sections from the book folders. A Rakefile generates HTML, EPUB, Mobi and PDF. Translations live in separate repositories. The book can be read online at git-scm.com/book.

## How it is wired
```mermaid
flowchart TD
  A["progit.asc"] --> B["ch01-getting-started.asc"]
  B --> C["book/01-introduction/sections/"]
  D["Rakefile"] --> A
  E["atlas.json"] --> A
  A --> F["theme/html, pdf, epub"]
```

## Trying it
```bash
bundle install
bundle exec rake book:build
bundle exec rake book:build_html
```

## Cost and gotchas
Free. Requires Ruby and Bundler to generate the books (missing from the prerequisites list). The README states that you "maybe" get all four formats. Creative Commons licence announced, not identified by GitHub.

## What it is not
Not a Git tool: it is a book. Reading online is enough; the repository is for building it or contributing.

## Alternatives
No alternative named in the README.

## For you
Adopt: a free Git reference, useful for any MLOps work; reading online is enough, no need to clone.
