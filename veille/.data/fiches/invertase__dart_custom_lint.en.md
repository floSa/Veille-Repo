# invertase/dart_custom_lint

> **Tools for writing custom Dart lint rules, no longer under active development.**

## The problem
Dart cannot cover every rule, notably those specific to third-party packages.

## What it actually does
Lets you write rules, quick fixes and assists, and run them from the command line for CI, with a debugger and hot reload. The maintainer now recommends the official `analysis_server_plugin` package.

## How it is wired
```mermaid
flowchart TD
  MELOS["melos.yaml"] --> CLI["custom_lint"]
  CLI --> BUILD["custom_lint_builder"]
  BUILD --> CORE["custom_lint_core"]
  CORE --> VIS["custom_lint_visitor"]
  GEN["lint_visitor_generator"] --> VIS
```

## Trying it
```bash
dart run custom_lint
```

## Cost and gotchas
Free, for a Dart project. `dart analyze` does not see these rules: you need the dedicated command in CI.

## What it is not
It is no longer a maintained project. It is not a set of ready-made rules but a means of writing them.

## Alternatives
The official `analysis_server_plugin` package, recommended by the README.

## For you
Skip, because it is archived and specific to Dart, outside your data stack.
