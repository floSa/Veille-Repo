# SnapKit/SnapKit

> **Swift DSL** simplifying Auto Layout constraints, for iOS and macOS developers.

## The problem
Writing Auto Layout constraints in native code is verbose and error-prone.

## What it actually does
You call `snp.makeConstraints` on a view; a chained builder produces activated constraints as native `LayoutConstraint`s. Targets iOS 14+, macOS 12+ and tvOS 14+.

## How it is wired
```mermaid
flowchart TD
  VD["ConstraintViewDSL.swift"] --> MK["ConstraintMaker.swift"]
  MK --> EX["MakerExtendable"]
  EX --> RL["MakerRelatable"]
  RL --> FN["MakerFinalizable"]
  FN --> C["Constraint.swift"]
  C --> LC["LayoutConstraint.swift"]
```

## Trying it
No command documented. Integration goes through Swift Package Manager, version 6.0.0, in `Package.swift`.

## Cost and gotchas
Free under MIT. Requires Xcode 26+ and the Swift 6.0+ toolchain.

## What it is not
Not a UI framework: it only handles Auto Layout constraints. It does not concern declarative interfaces not based on Auto Layout.

## Alternatives
Not documented.

## For you
Skip, since it is an Apple interface building block unrelated to data, AI or MLOps.
