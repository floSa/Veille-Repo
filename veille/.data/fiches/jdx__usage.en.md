# jdx/usage

> KDL specification and tool to describe a CLI once and generate its companion material.

## The problem
A command's help, shell completions, man pages and documentation are maintained by hand and drift apart.

## What it actually does
You describe commands, options and arguments in a KDL file, then `usage` generates completions, Markdown, man pages and TypeScript or Python SDKs. A Rust framework (`usage-rs`) derives the parser and the specification from structures. Scripts can declare their arguments in comments.

## How it is wired
```mermaid
flowchart TD
  EXA["examples usage.kdl"] --> LIB["lib/src"]
  LIB --> CLI["cli/src"]
  DER["derive/src"] --> RS["usage-rs/src"]
  RS --> ARGV["argv/src"]
  CLAP["clap_usage/src"] --> LIB
  CORP["corpus"] --> CONF["conformance/tests"]
  CONF --> ARGV
```

## Trying it
```bash
mise use -g usage
brew install usage
cargo install usage-cli --locked
usage lint mycli.usage.kdl
usage generate markdown --file mycli.usage.kdl --out-file reference.md
```

## Cost and gotchas
Free, MIT. The generated completion scripts need `usage` at completion time.

## What it is not
It is not a Python CLI framework. The Go version is a prerelease not to be adopted.

## Alternatives
None named as a replacement; the README offers a migration from clap.

## For you
Worth watching if you maintain operations shell scripts: declaring arguments in comments avoids rewriting the help.
