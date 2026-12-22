# Catrobat/Paintroid-Flutter

> **Mobile drawing editor** Pocket Paint rewritten in Flutter, linked to Catroid.

## The problem
Drawing and making parts of an image transparent on a phone, with code shared across platforms.

## What it actually does
A Flutter app: screens in `lib/ui`, logic and tools in `lib/core`, colour picker in a separate package. Three levels of tests (unit, widget, integration), with or without a device.

## How it is wired
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> APP["lib/app.dart"]
  APP --> UI["lib/ui"]
  UI --> CORE["lib/core"]
  UI --> CP["packages/colorpicker"]
  UNIT["test/unit"] --> CORE
  INT["test/integration"] --> APP
```

## Trying it
```bash
make get
make run
make test
```

## Cost and gotchas
Flutter at the version pinned in the CI workflow (fvm recommended). Bugs are reported on Jira.

## What it is not
It is not necessarily the version published in the stores: the README points to Pocket Paint without saying which one.

## Alternatives
No alternative named in the README.

## For you
Skip: a drawing app, with no data or AI use.
