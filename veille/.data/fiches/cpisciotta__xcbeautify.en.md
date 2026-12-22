# cpisciotta/xcbeautify

> **Log formatter** for xcodebuild and swift test, for Swift developers and their CI.

## The problem
xcodebuild output is verbose and errors get buried in it.

## What it actually does
It colours and condenses the output read from standard input.
It produces JUnit reports.
Dedicated renderers annotate GitHub Actions, TeamCity and Azure DevOps.

## How it is wired
```mermaid
flowchart TD
  C["Xcbeautify.swift"] --> B["XCBeautifier.swift"]
  B --> P["Parser.swift"]
  P --> R["XCRegex.swift"]
  P --> F["Formatter.swift"]
  F --> T["TerminalRenderer.swift"]
  F --> G["GitHubActionsRenderer.swift"]
  B --> J["JUnitReporter.swift"]
```

## Trying it
```bash
brew install xcbeautify
set -o pipefail && xcodebuild [flags] | xcbeautify
swift test [flags] 2>&1 | xcbeautify
```

## Cost and gotchas
Free. Without `pipefail`, the xcodebuild error code is lost in CI.

## What it is not
Not a build or test tool. Useful only within the Swift ecosystem.

## Alternatives
- xcpretty: a comparable tool cited by the author.

## For you
Skip unless you maintain an iOS or macOS CI.
