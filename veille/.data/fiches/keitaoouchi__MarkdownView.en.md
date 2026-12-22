# keitaoouchi/MarkdownView

> **Markdown rendering for iOS** based on WKWebView, for UIKit or SwiftUI developers.

## The problem
Displaying rich Markdown with highlighted code in an iOS application requires some assembly.

## What it actually does
Converts Markdown to HTML with markdown-it and highlight.js.
Dark mode, custom CSS, plugins such as KaTeX.
Reports height and links back to Swift; web view pool.

## How it is wired
```mermaid
flowchart TD
  MU["MarkdownUI.swift"] --> MV["MarkdownView.swift"]
  MV --> WF["MarkdownWebViewPool.swift"]
  WF --> SB["MarkdownScriptBuilder.swift"]
  SB --> ST["styled.html"]
  ST --> EB["MarkdownEventBridge.swift"]
  EB --> MV
  BM["build.mjs"] --> ST
```

## Trying it
No shell command: add via Swift Package Manager `https://github.com/keitaoouchi/MarkdownView.git`, from 2.1.0.

## Cost and gotchas
iOS 16 and Swift 6 minimum. Each view relies on a WKWebView, heavier than native rendering.

## What it is not
Not a native Markdown renderer.
Not an editor.

## Alternatives
No alternative named in the README.

## For you
Skip: an iOS building block, only useful for a mobile application displaying model answers.
