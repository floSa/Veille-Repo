# YenalyLiew/Han1meViewer

> **Android video viewing application, published for learning purposes.**

## The problem
Not documented by the README.

## What it actually does
Android (7.0 minimum) viewing application, judging from code analysis.
It is split into two Gradle modules: app for the interface, yenaly_libs for the shared utilities.
The README details no features.

## How it is wired
```mermaid
flowchart TD
  SET["settings.gradle.kts"] --> ABG["app/build.gradle.kts"]
  SET --> YBG["yenaly_libs/build.gradle.kts"]
  TOML["gradle/libs.versions.toml"] --> ABG
  ABG --> APP["app/src"]
  YBG --> YL["yenaly_libs/src"]
  YL --> APP
```

## Trying it
No documented command.

## Cost and gotchas
Free; the README states that it provides neither a download method nor instructions.
Last push more than a year ago.

## What it is not
Not a documented product nor meant to be distributed: stated use is learning and code exchange.

## Alternatives
No alternative named in the README.

## For you
Skip it, for lack of documentation and of any link with data or AI.
