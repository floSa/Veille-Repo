# ming1016/SwiftPamphletApp

> **Swift handbook as a macOS application**, in Chinese, with personal resource management.

## The problem
Notes, links and examples for learning Apple development get scattered, and pages disappear.

## What it actually does
Content on Swift, SwiftUI, SwiftData and computing.
Bookmarks, offline saving of pages, links between concepts and resources, tracking of GitHub repositories.
Built with SwiftData.

## How it is wired
```mermaid
flowchart TD
  X["project.pbxproj"] --> G["Guide"]
  G --> I["InfoOrganizer"]
  I --> S["SharePackage"]
  G --> R["Resource"]
  I --> R
```

## Trying it
No documented command: install from the Mac App Store.

## Cost and gotchas
macOS only; GitHub tracking requires a token entered in the settings.

## What it is not
It is neither official Apple documentation nor a cross-platform tool.

## Alternatives
None named in the README.

## For you
Ignore unless you are learning Swift in Chinese: no benefit on the data side.
