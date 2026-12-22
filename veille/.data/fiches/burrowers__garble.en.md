# burrowers/garble

> **Go binary obfuscator** that wraps the build chain, for distributing private code.

## The problem
A Go binary keeps a lot of information about the source code: names, positions, build metadata, even after stripping symbols.

## What it actually does
Replaces identifiers, package paths and positions with short hashes, removes build and debug information. `-literals` obfuscates strings, `-tiny` removes even more (binary about 15% smaller). Builds are reproducible, and `garble reverse` reads stack traces back if you have the sources.

## How it is wired
```mermaid
flowchart TD
  main["main.go"] --> cache["cache_pkg.go et cache_shared.go"]
  main --> trans["transformer.go"]
  trans --> hash["hash.go"]
  trans --> lit["internal/literals/"]
  trans --> ctrl["internal/ctrlflow/"]
  main --> patcher["internal/patcher/"]
  main --> rev["reverse.go"]
```

## Trying it
```bash
go install mvdan.cc/garble@latest
garble build [build flags] [packages]
garble -h
```

## Cost and gotchas
Free. Requires Go 1.27 or later and `git`; a build takes about twice as long. A lost custom `-seed` makes `garble reverse` unusable.

## What it is not
Not absolute protection: literal obfuscation is reversible with enough effort. Exported methods are not obfuscated and Go plugins are not supported.

## Alternatives
None named in the README.

## For you
Skip unless you ship a Go binary with private code to a client: the rest of a data / MLOps profile has no use for it.
