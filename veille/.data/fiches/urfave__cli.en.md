# urfave/cli

> **Declarative Go library** for building command-line tools with subcommands and flags.

## The problem
Parsing arguments, help and completion by hand in Go produces repetitive code.

## What it actually does
It handles commands and subcommands with aliases, typed flags, combined short flags and flexible help.
It offers completion for bash, zsh, fish and PowerShell, with no dependency outside the standard library.
Values can come from environment variables, files or a module for structured formats.

## How it is wired
```mermaid
flowchart TD
  C["command.go"] --> S["command_setup.go"]
  S --> P["command_parse.go"]
  P --> F["flag.go"]
  F --> V["value_source.go"]
  P --> R["command_run.go"]
  R --> H["help.go"]
  C --> Co["completion.go"]
```

## Trying it
No command documented in the README: see the documentation site, built from `./docs`.

## Cost and gotchas
Free under MIT. Requires the Go toolchain.
Man and Markdown documentation goes through the separate `urfave/cli-docs` module.

## What it is not
Not a ready-to-use tool nor a complete application framework.
Reading YAML or JSON files requires `urfave/cli-altsrc`.

## Alternatives
not documented

## For you
Worth watching: relevant only if you write infrastructure tools in Go; in Python the need is solved elsewhere.
