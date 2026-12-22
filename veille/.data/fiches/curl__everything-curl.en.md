# curl/everything-curl

> **Open book about curl**, the tool and libcurl, for beginners and experienced developers alike.

## The problem
curl has many options, and the man page explains neither the context nor the project.

## What it actually does
Documents the command-line tool, the libcurl library, the internals and the project.
Read by chapter, in any order.
Available online, as PDF and ePUB; rendering uses mdBook.

## How it is wired
```mermaid
flowchart TD
  A["SUMMARY.md"] --> B["usingcurl/"]
  A --> C["libcurl/"]
  B --> F["Makefile"]
  C --> F
  F --> G["template.html"]
  F --> I["epub.txt et pdf.txt"]
  J["checkmd et spellcheck.sh"] --> F
```

## Trying it
No command documented: read online at https://everything.curl.dev.

## Cost and gotchas
Free, CC-BY-4.0 licence: attribution required on reuse.

## What it is not
Not curl itself or an exhaustive option reference.
The author states that the book is never finished.

## Alternatives
No alternative named in the README.

## For you
Keep it handy: curl is used to test model and service APIs, and this book answers questions beyond the manual.
