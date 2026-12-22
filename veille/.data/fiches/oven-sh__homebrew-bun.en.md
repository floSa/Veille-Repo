# oven-sh/homebrew-bun

> **Official Homebrew tap for installing Bun on macOS and Linux.**

## The problem
Installing and pinning a precise version of Bun with Homebrew.

## What it actually does
Provides a current formula and one formula per published version.
`release.rb` generates a new one at each release.

## How it is wired
```mermaid
flowchart TD
  R["scripts/release.rb"] --> C["Formula/bun.rb"]
  R --> V["Formula/bun@1.5.0.rb"]
  T["brew tap oven-sh/bun"] --> C
  T --> V
  D["README.md"] --> T
```

## Trying it
```bash
brew tap oven-sh/bun
brew install bun
brew install bun@1.5.0
brew upgrade bun
```

## Cost and gotchas
Free (MIT). Requires Homebrew.
`bun upgrade` also works, but `brew upgrade` is recommended.

## What it is not
Not Bun itself, only its installation recipes.

## Alternatives
None named in the README.

## For you
Skip as a repository to follow: use it only to install Bun on your machine.
