# gonzalezreal/swift-markdown-ui

> SwiftUI library that displays and styles Markdown in Apple applications.

## The problem
SwiftUI's native Markdown rendering handles tables, task lists and code blocks poorly. Styling them takes a lot of code.

## What it actually does
A `Markdown` view renders a string compatible with GitHub Flavored Markdown: headings, lists, images, tables, quotes. Content can also be composed with a dedicated language and pre-parsed. Built-in or custom themes set the text and block styles.

## How it is wired
```mermaid
flowchart TD
  P["Package.swift"] --> S["Sources/MarkdownUI"]
  D["Documentation.docc"] --> S
  T["Tests/MarkdownUITests"] --> S
  E["Examples/Demo"] --> S
  I[".spi.yml"] --> P
```

## Trying it
No shell command: add the Swift dependency `https://github.com/gonzalezreal/swift-markdown-ui` from version 2.0.2.

## Cost and gotchas
macOS 12 or iOS 15 minimum; tables require macOS 13 or iOS 16. Library in maintenance mode.

## What it is not
It is no longer where new development happens. It is not a Markdown editor.

## Alternatives
- Textual: the successor designated by the author for any new project.

## For you
Skip: an Apple interface library in maintenance, and even a Swift developer is directed to Textual.
