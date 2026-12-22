# ethereumbook/ethereumbook

> **Source of the book** Mastering Ethereum, second edition, for smart contract developers.

## The problem
Learning Ethereum from scattered articles gives an incomplete view.

## What it actually does
It contains the text in Markdown, assembled with mdBook: preface, introduction and 17 chapters.
An online version and a purchase on Amazon are offered.

## How it is wired
```mermaid
flowchart TD
  B["book.toml"] --> S["src/SUMMARY.md"]
  S --> P["preface.md"]
  S --> I["intro.md"]
  I --> C1["chapter_1.md"]
  C1 --> C9["chapter_9.md"]
  C9 --> C17["chapter_17.md"]
```

## Trying it
No documented command.

## Cost and gotchas
Free online reading; no licence declared in the catalogue, do not reuse the text without checking.

## What it is not
Not a development tool or library.

## Alternatives
not documented

## For you
Skip: a book about blockchain, outside data and AI.
