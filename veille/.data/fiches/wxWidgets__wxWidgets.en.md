# wxWidgets/wxWidgets

> **A C++ GUI framework** with native controls, for cross-platform desktop applications.

## The problem
Maintaining a separate native interface for Windows, macOS and Linux triples the work.
Differences outside the interface add to it.

## What it actually does
Exposes a single API in `include/wx`, implemented by a common core then per platform (msw, gtk, osx).
Targets Windows, Unix systems with GTK+ and macOS, with any C++11 compiler.
Ships more than a hundred samples and extensive documentation.

## How it is wired
```mermaid
flowchart TD
  inc["include/wx"] --> com["src/common"]
  com --> msw["src/msw"]
  com --> gtk["src/gtk"]
  com --> osx["src/osx"]
  cm["CMakeLists.txt"] --> com
  samples["samples"] --> inc
  tests["tests"] --> inc
```

## Trying it
No command in the README; build instructions are per platform in `docs/`.

## Cost and gotchas
Free, including for commercial use according to the README: wxWidgets license, a modified LGPL.
The catalogue detects no license: read the text before redistributing. C++98 and XP require the 3.2 branch.

## What it is not
It is not a web or mobile framework.
Commercial support is separate.

## Alternatives
No alternative named in the README.

## For you
Skip: desktop interfaces in C++, whereas your data tools are built in Python or on the web.
