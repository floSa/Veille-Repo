# sarensw/MacPacker

> **Native archive manager for macOS**, to browse and selectively extract.

## The problem
macOS's built-in tool forces you to extract everything to retrieve a single file.

## What it actually does
Opens more than 40 formats, browses without extracting, enters nested archives, extracts by drag and drop. Edits ZIPs in place. Finder and Quick Look extensions. Detection by file signature.

## How it is wired
```mermaid
flowchart TD
  APP["MacPackerApp.swift"] --> V["ArchiveContentViewer"]
  QL["QuickLookExtension"] --> EX["ArchiveExtractor.swift"]
  V --> EX
  EX --> SEL["ArchiveEngineSelector.swift"]
  SEL --> E7["Archive7ZipEngine.swift"]
  E7 --> C["sevenzip_bridge.cpp"]
```

## Trying it
```bash
brew install --cask macpacker
```

## Cost and gotchas
macOS 14.6 minimum. Building requires Xcode 16 and a clone with submodules. The App Store version arrives a few days after the others.

## What it is not
Not cross-platform. In-place editing is limited to ZIP. The project describes itself as early and announces breaking changes.

## Alternatives
- 7-Zip: cited inspiration, outside the native Mac ecosystem.

## For you
Keep an eye on it if you work on a Mac: handy for extracting one file from a large data archive, with no role in a pipeline.
