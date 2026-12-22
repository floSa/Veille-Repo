# LiYanan2004/MarkdownView

> **Markdown rendering in SwiftUI**, with progressive streaming and formulas, for Apple applications.

## The problem
Cleanly displaying Markdown that arrives as it streams, like a model's answer, takes work.

## What it actually does
It parses with swift-markdown, CommonMark compliant, and renders as native views.
It handles incremental streaming, LaTeX, SVG images and text selection.
The renderers for images, links and directives are replaceable.

## How it is wired
```mermaid
flowchart TD
  PS["Package.swift"] --> SRC["Sources/MarkdownView"]
  SRC --> MR["MarkdownReader.swift"]
  SRC --> MT["MarkdownText.swift"]
  SRC --> TC["MarkdownTableOfContentReader.swift"]
  EA["ExamplesApp.swift"] --> CV["ContentView.swift"]
  CV --> SRC
```

## Trying it
No shell command. Swift Package Manager dependency:
```bash
.package(url: "https://github.com/LiYanan2004/MarkdownView.git", branch: "main")
```

## Cost and gotchas
Free, MIT. iOS 16 or macOS 13 minimum; formulas and selection limited to iOS and macOS.

## What it is not
It is not a Markdown editor.
It is not usable outside Apple platforms.

## Alternatives
None named in the README.

## For you
Skip unless you develop an Apple client for an LLM, the only case where streaming rendering is useful.
