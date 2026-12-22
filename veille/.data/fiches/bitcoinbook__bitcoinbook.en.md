# bitcoinbook/bitcoinbook

> **Full text** of the book Mastering Bitcoin in three editions, for developers curious about the protocol.

## The problem
Understanding Bitcoin from scattered posts leaves gaps on keys, transactions and mining.

## What it actually does
It gathers the asciidoc sources of the book published by O'Reilly, assembled by `book.adoc`.
The content goes from protocol basics to the network, the blockchain and mining, with Python scripts and figures.
It can be read online chapter by chapter from `BOOK.md`.

## How it is wired
```mermaid
flowchart TD
  B["book.adoc"] --> C1["ch01 et ch02"]
  B --> C4["ch04 à ch06 clés et transactions"]
  B --> C10["ch10 à ch12 réseau et minage"]
  PY["rpc_block.py"] --> C4
  DT["taproot1.dot"] --> C10
  A["atlas.json et theme/"] --> B
```

## Trying it
No documented command: open `BOOK.md` in the browser.

## Cost and gotchas
Free to read. Licenses vary by edition: see LICENSE before any reproduction.
Some internal links do not work on GitHub.

## What it is not
Not Bitcoin software or a library.
The README documents no freely distributed PDF edition.

## Alternatives
undocumented

## For you
Skip: a reference work on cryptocurrency, unrelated to data or MLOps apart from cryptographic curiosity.
