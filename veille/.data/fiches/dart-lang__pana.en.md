# dart-lang/pana

> **Dart package analyzer** that scores their quality, used by the pub.dev site.

## The problem
Judging a package's quality before adopting or publishing it.

## What it actually does
Calls the Dart or Flutter SDK executables.
Scores conventions, documentation, platforms, static analysis and dependency freshness.
Detects licenses from SPDX data.

## How it is wired
```mermaid
flowchart TD
  A["bin/pana.dart"] --> B["lib/pana.dart"]
  C["bin/batch.dart"] --> B
  B --> D["lib/src"]
  D --> E["lib/models.dart"]
  F["third_party/spdx"] --> G["license_detector_bin.dart"]
  G --> D
```

## Trying it
```bash
dart pub global activate pana
pana --hosted <published package name>
```

## Cost and gotchas
Free. The Dart (or Flutter) SDK is required.

## What it is not
It is not a security audit or a tool for languages other than Dart.

## Alternatives
None named in the README.

## For you
Skip it unless you publish Dart packages.
