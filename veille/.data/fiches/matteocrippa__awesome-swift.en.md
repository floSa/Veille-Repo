# matteocrippa/awesome-swift

> A **curated list** of Swift libraries and resources, for Apple developers.

## The problem
Finding a suitable Swift library requires digging through many sources.

## What it actually does
Sorts guides, tools and libraries by category, including an AI section.
Content is edited in `contents.json`, the README being its published view.
Announces 1,107 projects at its August 2026 update.

## How it is wired
```mermaid
flowchart TD
  J["contents.json"] --> R["README.md"]
  R --> G["Guides"]
  R --> L["Libs"]
  L --> AI["AI"]
  L --> D["Data Management"]
  L --> N["Network"]
```

## Trying it
No documented command: you browse the README.

## Cost and gotchas
Free, CC0. A listed entry is not a verified entry; check each project's activity.

## What it is not
Not a package manager nor a comparison.
Limited to the Swift ecosystem.

## Alternatives
- open-source-ios-apps: complete applications rather than libraries.
- awesome-macOS: software for macOS.

## For you
Skip it except for an on-device inference project on Apple hardware: Swift is not your ecosystem.
