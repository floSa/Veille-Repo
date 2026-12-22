# fluttergems/fluttergems

> **Contribution point** for the Flutter Gems site, a package directory for Flutter developers.

## The problem
Finding a Flutter package by category, and getting your own listed there.

## What it actually does
Receives package proposals in the table of `CONTRIB.md`.
The README details the process: fork, add a line, then pull request.
Open source applications now go into another repository.
`hello.dart` is only an example.

## How it is wired
Simplified diagram drawn from the code.
```mermaid
flowchart TD
  A["README.md"] --> B["CONTRIB.md tableau des paquets"]
  A --> C["hello.dart"]
  D[".gitignore"] --> A
  B --> E["Pull request"]
```

## Trying it
No documented command: everything is done from GitHub's web interface.

## Cost and gotchas
Free, with a GitHub account to propose a package.
No license declared on the content.

## What it is not
It is not the site's code or the full directory.
It is only the drop box for contributions.

## Alternatives
- fluttergems/awesome-open-source-flutter-apps: for complete applications.

## For you
Skip it, since it only serves to publish a Flutter package.
