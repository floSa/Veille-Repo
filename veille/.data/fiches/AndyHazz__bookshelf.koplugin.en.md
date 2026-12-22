# AndyHazz/bookshelf.koplugin

> **A bookshelf-style home screen for the KOReader e-reader software.**

## The problem
KOReader's file browser is not designed for browsing through a library.

## What it actually does
Displays books as a cover grid, a list or spines.
Sorts by series, authors, genres, collections or folders.
Shows cover, summary, rating and progress.
Opens up to online catalogs, themes and micro-modules.

## How it is wired
Diagram based on the repository's documentation, with no calls verified in the code.
```mermaid
flowchart TD
  K["KOReader"] --> M["main.lua"]
  M --> S["lib/bookshelf_sources.lua"]
  S --> F["lib/bookshelf_filter.lua"]
  S --> O["lib/bookshelf_opds_source.lua"]
  S --> V["lib/bookshelf_view_mode.lua"]
  V --> B["lib/bookshelf_book_repository.lua"]
```

## Trying it
No command documented. Unzip `bookshelf.koplugin.zip` into the plugins folder, then restart KOReader.

## Cost and gotchas
Free; paid theme packs exist on Ko-fi.
Requires KOReader v2025.08 at minimum and the Cover browser plugin enabled.

## What it is not
It is neither a standalone e-reader nor a desktop library manager.

## Alternatives
None named in the README.

## For you
Skip it for work: it is reading comfort, unrelated to data or AI.
