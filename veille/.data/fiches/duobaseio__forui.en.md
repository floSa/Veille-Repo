# duobaseio/forui

> **Library of understated Flutter widgets** inspired by shadcn/ui, for app developers.

## The problem
Flutter's default components impose a style that takes a lot of reworking.

## What it actually does
More than fifty customizable widgets, a visual theme editor and a CLI that generates themes and styles.
Translations, a `forui_hooks` package for Flutter Hooks and separate icons.
Tested against every Flutter change.

## How it is wired
```mermaid
flowchart TD
  CLI["forui_cli"] --> FU["forui/lib"]
  CRE["create/lib"] --> FU
  HK["forui_hooks"] --> FU
  FU --> FT["forui/test"]
  FU --> FE["forui/example"]
  SN["docs_snippets"] --> DOC["docs"]
```

## Trying it
No install command in the README. The nightly version is added in `pubspec.yaml` via the `nightly` branch.
```bash
flutter --version
```

## Cost and gotchas
Free, license to be checked. Version 0.26.0 or later requires Flutter 3.47.0 or later.
Nightly builds are not guaranteed stable.

## What it is not
Not an application or a complete framework: only the UI.
Still a 0.x version: API breaks remain possible.

## Alternatives
- shadcn-ui/ui: the inspiration, to prefer for a React web UI rather than Flutter.

## For you
Skip it for data / MLOps: only useful if you are building a Flutter application.
