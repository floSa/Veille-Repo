# pointfreeco/swift-issue-reporting

> **Reports anomalies in Swift code as runtime warnings and test failures.**

## The problem
Code paths that should never run go unnoticed, or crash the application.
Libraries want to alert without stopping the program.

## What it actually does
`reportIssue` produces a purple warning in Xcode.
Configurable reporters trigger a breakpoint, a fatal error or custom sending.
In a test context (Swift Testing or XCTest), each report becomes a failure.

## How it is wired
```mermaid
flowchart TD
  RI["ReportIssue.swift"] --> IR["IssueReporter.swift"]
  IR --> DR["DefaultReporter.swift"]
  IR --> BR["BreakpointReporter.swift"]
  IR --> FR["FatalErrorReporter.swift"]
  RI --> TC["TestContext.swift"]
  TC --> XT["XCTest.swift et SwiftTesting.swift"]
```

## Trying it
No documented command; usage in code:
```swift
reportIssue("'items' should never be empty.")
```

## Cost and gotchas
Free; for Swift projects only.
By default, the application continues after reporting.

## What it is not
Not a crash tracking service.
Not a test framework: it plugs into Swift's.

## Alternatives
None named in the README.

## For you
Skip it outside Apple development: nothing for Python or MLOps, even if the idea of non-blocking assertions is a good one.
