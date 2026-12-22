# zensical/zensical

> **Static site generator** for Markdown documentation, by the creators of Material for MkDocs.

## The problem
Publishing clean, searchable documentation from Markdown requires tooling.
Existing MkDocs projects want a successor without rewriting everything.

## What it actually does
Builds a searchable, customizable site, in more than 60 languages, from Markdown files.
The Rust core orchestrates navigation, templates and MkDocs-compatible plugins; Markdown rendering stays in Python.
Local server with rebuild on change.

## How it is wired
```mermaid
flowchart TD
  PM["main.py"] --> PC["config.py"]
  PC --> WF["workflow.rs"]
  WF --> ST["structure/nav.rs"]
  WF --> PR["markdown/render.py"]
  WF --> TP["template.rs"]
  WT["zensical-watch"] --> WF
  SV["zensical-serve"] --> WF
```

## Trying it
No command documented in the README; it refers to the online documentation. PyPI packages and Docker images are published.

## Cost and gotchas
Free, MIT. Studio and Spark, offered alongside, are optional; Spark sells early access and support.
Young project (2025).

## What it is not
Not an API reference generator on its own.
MkDocs compatibility does not guarantee all plugins.

## Alternatives
MkDocs: established ecosystem with which Zensical aims to be compatible.

## For you
Worth watching: a natural candidate for the docs of an ML project, especially if you already use MkDocs.
