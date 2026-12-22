# swiftlang/swift-book

> **Source of the official book** on the Swift language, written in Markdown and built with DocC.

## The problem
You need an up-to-date language reference, and a place to propose corrections.

## What it actually does
Contains the book text under `TSPL.docc`: guided tour, language guide and reference manual. Scripts extract the grammar, check the content and publish.

## How it is wired
```mermaid
flowchart TD
  A["TSPL.docc"] --> B["GuidedTour"]
  A --> C["LanguageGuide"]
  A --> D["ReferenceManual"]
  D --> E["extract_grammar.awk"]
  A --> F["publish-book"]
```

## Trying it
```bash
docc preview TSPL.docc
xcrun docc preview TSPL.docc
```

## Cost and gotchas
DocC comes from a Swift toolchain or from Xcode (second command in that case).

## What it is not
Not the compiler or application examples. To read the book, the docs.swift.org site is enough.

## Alternatives
None mentioned in the README.

## For you
Skip: documentation of an Apple language, outside the data and MLOps field.
