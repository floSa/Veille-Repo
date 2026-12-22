# google/styleguide

> Google's **coding conventions** by language, for teams that want a common style.

## The problem
Without shared rules, each file has its own style and reviews turn into debates of taste.

## What it actually does
An index of guides: Python, Shell, R, C++, Java, Go, TypeScript, JSON, Markdown, among others.
Editor configuration files (Eclipse, Emacs, Vim) accompany some guides.
A few guides (Angular, Dart, Kotlin) are hosted elsewhere.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> PY["pyguide.md"]
  R --> SH["shellguide.md"]
  R --> RG["Rguide.md"]
  R --> CPP["cppguide.html"]
  R --> J["jsoncguide.html"]
  JS["jsguide.js"] --> T["styleguide.js"]
```

## Trying it
No documented command: you read the guide for the language you want.

## Cost and gotchas
Free. The README announces CC-By 3.0 for the guides and Apache 2.0 for the code examples.

## What it is not
Not a linter: nothing is enforced automatically. These rules answer Google's needs, and some are arbitrary.

## Alternatives
None named in the README.

## For you
Adopt it as a base: the Python and Shell guides save you from inventing conventions for a shared ML repository.
