# google/comprehensive-rust

> Multi-day Rust **course** designed by the Android team, for experienced engineers.

## The problem
Training a team coming from C++ or Java in Rust requires structured material with exercises.

## What it actually does
Covers syntax, generics and error handling, with Android, Chromium, embedded and concurrency sections.
The content is in Markdown, assembled by mdbook with in-house preprocessors.
Translations are managed and code snippets are tested.
The course is online, with nothing to install.

## How it is wired
```mermaid
flowchart TD
  S["src"] --> SU["src/SUMMARY.md"]
  SU --> B["book.toml"]
  PO["po"] --> B
  X["xtask"] --> B
  MC["mdbook-course"] --> B
  B --> T["theme"]
```

## Trying it
```bash
git clone https://github.com/google/comprehensive-rust/
cd comprehensive-rust
cargo xtask install-tools
cargo xtask serve
```

## Cost and gotchas
Free. To build the site locally, you need Rust and Bazel (not in the list of prerequisites).
On Windows, enable symbolic links and developer mode.

## What it is not
Not ideal for self-study: the course is designed for a classroom, with questions and commented compilation errors.
Not a library.

## Alternatives
None named in the README.

## For you
Follow it if you want to write fast extensions for Python or inference in Rust: solid, free material.
