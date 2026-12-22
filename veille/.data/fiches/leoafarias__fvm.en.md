# leoafarias/fvm

> Per-project **Flutter version manager**, for mobile developers and teams.

## The problem
Switching Flutter channels is slow and team members end up with diverging versions.

## What it actually does
Installs several Flutter SDKs, pins one per project and switches without reinstalling. Distributed through pub.dev, GitHub binaries, Homebrew, Chocolatey and Docker; an MCP server exposes the CLI to agents.

## How it is wired
```mermaid
flowchart TD
  main["bin/main.dart"] --> run["runner.dart"]
  run --> use["use_command.dart"]
  use --> wf["use_version.workflow.dart"]
  wf --> cache["ensure_cache.workflow.dart"]
  cache --> cs["cache_service.dart"]
  mcp["fvm_mcp server.dart"] --> main
```

## Trying it
No usage command in the README; see the Getting Started guide.

## Cost and gotchas
Free. Multiple SDKs take up disk space; developing the repository requires Dart 3.6 or later.

## What it is not
Not Flutter itself nor a build tool. The README mostly details the release procedure.

## Alternatives
None named in the README.

## For you
Skip it: useful only if you develop in Flutter.
