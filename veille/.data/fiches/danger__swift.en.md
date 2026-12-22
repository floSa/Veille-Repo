# danger/swift

> Swift version of Danger, to automate pull request review rules in CI.

## The problem
The same remarks keep coming up in review (forgotten changelog, convention not followed) and take up reviewers' time. They need to be checked automatically.

## What it actually does
You write a typed Dangerfile in Swift that reads the modified files and the PR metadata. It posts messages, warnings or failures on the PR. Plugins share rules between repositories. The runner relies on danger-js, which must be installed alongside.

## How it is wired
```mermaid
flowchart TD
  RM["Runner/main.swift"] --> RUN["Commands/Runner.swift"]
  RUN --> CLI["CliArgsParser.swift"]
  RUN --> GEN["DangerFileGenerator.swift"]
  RUN --> RJS["RunDangerJS.swift"]
  RJS --> DSL["DangerDSL.swift"]
  GEN --> DEP["PackageManager.swift"]
  DSL --> GH["GitHubDSL.swift"]
```

## Trying it
```bash
brew install danger/tap/danger-swift
danger-swift ci
```

## Cost and gotchas
Free, but requires Swift (5.8 for the latest version), Node for danger-js and a GitHub token in CI. Cache `.build` or `~/.danger-swift`.

## What it is not
It is not a linter: it runs the rules you write. Outside Mac, installation goes through a clone and `make install`. The README attributes maintenance to a single person.

## Alternatives
None named in the README as a replacement.

## For you
Skip it in data and MLOps, as the rules are written in Swift: without Swift code in the team, the entry step is not justified.
