# wasmerio/Python-Scripts

> **Collection of more than sixty small** Python automation **scripts**, contributed by the community.

## The problem
Simple repetitive tasks (renaming, converting, merging PDFs) get rewritten again and again.

## What it actually does
Each folder contains a script and its README: files, images, PDF, JSON to CSV or YAML, small games.
The collection also includes sensitive examples (keylogger, code from the book Black Hat Python) to be handled with care.

## How it is wired
```mermaid
flowchart TD
  U["update_readmes.py"] --> R["README.md"]
  R --> A["Arrange It"]
  R --> D["Duplicate Finder"]
  R --> P["PDF Merger"]
  R --> S["Web Scraper"]
  R --> C["Currency Script"]
```

## Trying it
No command documented at the root; each folder has its README.

## Cost and gotchas
Free, with an obligation to credit the contributor according to the README. Dependencies differ from one script to another.

## What it is not
It is not a library: no shared tests, no consistent quality.
Some scripts (Twitter API, LinkedIn) may no longer work.

## Alternatives
Undocumented: no competing repository named.

## For you
Skip, because these are beginner exercises; better to write the script with the reference libraries.
