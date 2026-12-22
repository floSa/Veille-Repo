# gonzalezreal/textual

> **Rich text engine** for SwiftUI, with Markdown, intended for Apple application developers.

## The problem
SwiftUI's `Text` handles structured documents, inline images and highlighted code poorly.

## What it actually does
Two views, `InlineText` and `StructuredText`, display inline text or blocks: headings, lists, tables, highlighted code, formulas, emoji, animated images. Selection and styles are customisable. Other formats plug in through the `MarkupParser` protocol. Successor of MarkdownUI.

## How it is wired
```mermaid
flowchart TD
  IN["InlineText.swift"] --> MP["MarkupParser.swift"]
  ST["StructuredText"] --> MP
  MD["Parseur Markdown"] --> MP
  ST --> BL["BlockContent.swift"]
  BL --> TF["TextFragment.swift"]
  IN --> TF
  ST --> AT["Résolution des pièces jointes"]
```

## Trying it
In `Package.swift`, no command to run:
```bash
.package(url: "https://github.com/gonzalezreal/textual", from: "0.1.0")
```

## Cost and gotchas
Free, Apple ecosystem only. The starting version is 0.1.0: the API may still change.

## What it is not
Neither a text editor nor a cross-platform library. The default Markdown parser is Foundation's.

## Alternatives
MarkdownUI, the cited predecessor, more focused on Markdown rendering alone.

## For you
Keep an eye on it if you build an LLM chat interface on iOS or macOS, where rendering responses is central.
