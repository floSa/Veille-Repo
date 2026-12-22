# pointfreeco/swift-perception

> **Backport of Swift's observation tools to older versions of Apple systems.**

## The problem
`@Observable` is not available if you still have to support older Apple systems.

## What it actually does
The `@Perceptible` macro replaces `@Observable` back to iOS 13 and macOS 10.15.
The view must be wrapped in `WithPerceptionTracking`, otherwise a warning appears at runtime.
`Bindable`, `Environment` and the `Perceptions` sequence are also backported.

## How it is wired
```mermaid
flowchart TD
  MAC["Perception/Macros.swift"] --> PM["PerceptibleMacro.swift"]
  EXP["Perception/Exports.swift"] --> PER["Perceptible.swift"]
  PER --> REG["PerceptionRegistrar.swift"]
  REG --> TRK["PerceptionTracking.swift"]
  WPT["WithPerceptionTracking.swift"] --> TRK
  BND["Bindable.swift"] --> PER
```

## Trying it
No documented command in the README. Usage:
```bash
# @Perceptible class FeatureModel { var count = 0 }
```

## Cost and gotchas
Free. Forgetting `WithPerceptionTracking` prevents the view from updating.

## What it is not
It is not useful if your minimum target already has native observation. It is not an architecture framework.

## Alternatives
No alternative named in the README, apart from Swift's official tools.

## For you
Skip it, since it is a compatibility tool for Apple apps, outside the data or AI field.
