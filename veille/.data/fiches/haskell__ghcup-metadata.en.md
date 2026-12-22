# haskell/ghcup-metadata

> **YAML tables** mapping Haskell tool versions to binary URLs, for GHCup.

## The problem
GHCup needs to know where to download each version according to architecture, platform and distribution.

## What it actually does
Publishes several channels: main, vanilla, prereleases, cross-compilation, third-party tools.
`ghcup-gen` validates the files and tests the links.
Modified YAML files are GPG-signed.

## How it is wired
```mermaid
flowchart TD
  GEN["ghcup-gen/Generate.hs"] --> M["ghcup-0.1.0.yaml"]
  VAL["ghcup-gen/Validate.hs"] --> M
  VAL --> P["ghcup-prereleases-0.1.0.yaml"]
  M --> SIG["signatures GPG"]
  V["ghcup-vanilla-0.1.0.yaml"] --> SIG
```

## Trying it
```bash
ghcup config add-release-channel prereleases
ghcup config set url-source vanilla
cabal run ghcup-gen -- check -f ghcup-0.0.8.yaml
```

## Cost and gotchas
Free; prereleases and cross compilers are experimental.
No licence declared.

## What it is not
Neither GHCup itself nor a binary repository.

## Alternatives
Not documented.

## For you
Skip: only useful if you manage a Haskell toolchain.
