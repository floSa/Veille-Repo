# ByteByteGoHq/system-design-101

> **Visual guides** to system design, in plain language, for engineers and candidates.

## The problem
Understanding how large systems work requires reading long, scattered documents.

## What it actually does
A topic index points to illustrated guides stored in Markdown.
The guides are under `data/guides`, the categories under `data/categories`.
No application: you read.

## How it is wired
```mermaid
flowchart TD
  reader(("Reader")) --> readme["README.md"]
  readme --> categories["data/categories"]
  categories --> guides["data/guides"]
  script["Script de génération du README"] --> readme
```

## Trying it
No documented command.

## Cost and gotchas
Free to read. GitHub does not identify the license: check before reusing a diagram. Last push in April 2025.

## What it is not
No implementations or performance measurements. The guides are overviews, not detailed references.

## Alternatives
No alternative repository named in the README.

## For you
Useful for refreshing your memory on a cache or a message queue before designing an inference service; occasional reference.
