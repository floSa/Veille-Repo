# exyte/SVGView

> **SwiftUI library** for displaying SVG files and interacting with their elements.

## The problem
SwiftUI does not let you easily manipulate the elements of an SVG.

## What it actually does
It parses an SVG and turns it into SwiftUI views.
You find an element by its identifier to add gestures, modify it or animate it.
Coverage of the SVG standards is tracked with W3C tests and remains partial.

## How it is wired
```mermaid
flowchart TD
  pkg["Package.swift"] --> par["Source/Parser"]
  par --> mod["Source/Model"]
  mod --> ui["Source/UI"]
  mod --> ser["Serializer.swift"]
  t11["SVG11Tests.swift"] --> par
  bt["BaseTestCase.swift"] --> w3c["SVGViewTests/w3c"]
```

## Trying it
No shell command. With Swift Package Manager:
```bash
# Package.swift
.package(url: "https://github.com/exyte/SVGView.git")
```

## Cost and gotchas
Free, MIT. Requires iOS 14, watchOS 7 or macOS 11, and Xcode 12.
Test your own SVGs, full support is only a goal.

## What it is not
It is not an SVG editor.
It is not portable outside Apple platforms.

## Alternatives
None named in the README.

## For you
Skip, as it is an Apple UI building block with no use for data or MLOps work.
