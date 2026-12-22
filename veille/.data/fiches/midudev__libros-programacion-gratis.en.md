# midudev/libros-programacion-gratis

> **Catalogue of free programming books** in Spanish, with a browsing site.

## The problem
Good free resources in Spanish are scattered and links go stale.

## What it actually does
Lists 308 resources in 42 sections, including AI and data, R and Python. The list lives in `library.ts`; an Astro site displays it, converts PDFs to EPUB and checks the links.

## How it is wired
```mermaid
flowchart TD
  LB["library.ts"] --> IX["index.astro"]
  CP["convert-pdfs-to-epub.mjs"] --> BK["public/books"]
  BK --> EM["epubManifest.json"]
  EM --> LE["pages leer"]
  CK["check-links.mjs"] --> LB
```

## Trying it
No documented command: see librosgratis.dev or the README.

## Cost and gotchas
Free. No licence declared for the repository, and each book has its own. Some resources are old.

## What it is not
It is not a course nor a quality-ranked selection. Part of the content remains in English.

## Alternatives
None named in the README.

## For you
Useful only if you read Spanish or train a Spanish-speaking audience.
