# ietf-wg-aipref/drafts

> **IETF drafts on AI content usage preferences**, for publishers and crawlers.

## The problem
Authors lack a common way to express whether their content may be used to train models.

## What it actually does
Defines a vocabulary of terms and their meaning.
Describes how to write preferences and convey them to crawlers.
Two Markdown sources compiled into HTML and text.

## How it is wired
```mermaid
flowchart TD
  VOCAB["draft-ietf-aipref-vocab.md"] --> MAKE["Makefile"]
  ATTACH["draft-ietf-aipref-attach.md"] --> MAKE
  MAKE --> OUT["HTML et texte"]
  CONTRIB["CONTRIBUTING.md"] --> README["README.md"]
  README --> OUT
```

## Trying it
```sh
make
```

## Cost and gotchas
IETF authoring tools have to be installed. Substantive discussion goes through the mailing list.

## What it is not
It is not an adopted standard: these are drafts.
It is not a technical blocking mechanism.

## Alternatives
No alternative named in the README.

## For you
Watch: if you collect web data to train models, these signals could become something you have to respect.
