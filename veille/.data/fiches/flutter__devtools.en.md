# flutter/devtools

> **Performance tool suite** for debugging Dart and Flutter applications.

## The problem
Without instrumentation, slowness and leaks in a Flutter application are hard to locate.

## What it actually does
A central application (`devtools_app`) and extensions, with shared packages for the interface and tests.
The README points to the documentation for installation and features.

## How it is wired
```mermaid
flowchart TD
  SHA["devtools_shared"] --> APP["devtools_app"]
  ASH["devtools_app_shared"] --> APP
  ASH --> EXT["devtools_extensions"]
  EXT --> APP
  TST["devtools_test"] --> APP
  TL["tool/lib"] --> CI["tool/ci"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Use implies Google's terms of service and data collection described in its privacy policy.

## What it is not
It is not a general-purpose profiler: only Dart and Flutter.
The README details no feature.

## Alternatives
Not documented: the README names no competitor.

## For you
Ignore it, unless you develop in Flutter; without a Dart application, the tool has nothing to analyse.
