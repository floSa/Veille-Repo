# StacDev/stac

> **Flutter framework** that describes interfaces in Dart, then renders them dynamically.

## The problem
Changing the interface of a published application normally requires a new release.

## What it actually does
From the code: a model package (`stac_core`), a rendering engine (`stac`), a command line, a VS Code extension and a playground. The supplied README is reduced to a pointer to `packages/stac/README.md`.

## How it is wired
```mermaid
flowchart TD
  BR["bricks/stac_parser/"] --> CLI["stac_cli/"]
  CLI --> CORE["stac_core/"]
  CORE --> STAC["stac/"]
  STAC --> WV["stac_webview/"]
  PLAY["stac_playground/"] --> STAC
  VS["tools/stac-vscode/"] --> CLI
```

## Trying it
No documented command.

## Cost and gotchas
Requires Flutter and Dart. An online service or possible cost are not documented here.

## What it is not
Not an AI interface generator. The exact capabilities still need to be checked in the package README.

## Alternatives
None cited in the README.

## For you
Skip it, since mobile interface development falls outside the data and MLOps scope.
