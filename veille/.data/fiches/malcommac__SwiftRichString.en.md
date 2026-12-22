# malcommac/SwiftRichString

> A Swift styled-text library, for Apple application developers.

## The problem
Building attributed strings by hand is verbose and repetitive.

## What it actually does
`Style` objects group reusable attributes.
It renders XML-tagged strings and applies styles by regular expression.
It inserts local or remote images and integrates with Interface Builder.

## How it is wired
```mermaid
flowchart TD
  proto["StyleProtocol.swift"] --> st["Style.swift"]
  proto --> grp["StyleGroup.swift"]
  grp --> xml["XMLStringBuilder.swift"]
  mgr["StylesManager.swift"] --> st
  ext["AttributedString+Extension.swift"] --> st
```

## Trying it
No command documented in the part of the README that was read, which shows Swift examples.

## Cost and gotchas
Free, with no external dependency; no push since July 2023.

## What it is not
Not an HTML engine: only simple tags are interpreted.
Not a Markdown rendering engine.

## Alternatives
None named in the README.

## For you
Skip it: a not very active Swift UI utility, unrelated to data or AI.
