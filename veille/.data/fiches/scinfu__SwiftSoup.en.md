# scinfu/SwiftSoup

> **Swift library** for parsing and manipulating HTML and XML, a port of jsoup.

## The problem
Extracting data from malformed HTML with regular expressions is fragile. Swift has no such tool built in.

## What it actually does
Parses HTML or XML from a string, a file or a URL, following HTML5 rules.
Searches with CSS selectors and traverses the DOM.
Modifies elements, attributes and text.
Sanitizes user content with a whitelist against XSS injections.

## How it is wired
```mermaid
flowchart TD
  PRS["Parser.swift"] --> TOK["Tokeniser.swift"]
  TOK --> TB["HtmlTreeBuilder.swift"]
  TB --> DOC["Document.swift"]
  DOC --> QP["QueryParser.swift"]
  QP --> COL["Collector.swift"]
  CLN["Cleaner.swift"] --> WL["Whitelist.swift"]
  CLN --> DOC
```

## Trying it
```bash
swift run -c release SwiftSoupProfile --fixtures /path/to/fixtures
```
To integrate it, add `.package(url: "https://github.com/scinfu/SwiftSoup.git", from: "2.6.0")` to `Package.swift`.

## Cost and gotchas
Free, Swift 5 for the 2.x versions. If a page's encoding is undetermined, the README advises parsing the raw bytes rather than `String(contentsOf:)`.

## What it is not
It is not a browser: no JavaScript is executed. It is not a crawler.

## Alternatives
No Swift alternative named in the README, which only cites jsoup as the Java origin.

## For you
Skip in data or AI, where HTML extraction is mostly done in Python; useful only if you write an Apple application.
