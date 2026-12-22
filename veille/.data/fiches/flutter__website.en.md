# flutter/website

> Sources of Flutter's documentation and showcase sites, for contributors.

## The problem
A framework's documentation must stay accurate, with code examples that match the sources.

## What it actually does
It generates docs.flutter.dev and flutter.dev with Jaspr, hosted on Firebase.
The `dash_site` tool serves, builds and checks the sites.
Code excerpts are synchronised from Dart files.

## How it is wired
```mermaid
flowchart TD
  ex["examples/"] --> exc["packages/excerpter"]
  exc --> docs["sites/docs"]
  tool["tool/dash_site"] --> docs
  tool --> www["sites/www"]
  docs --> dep["cloud_build/deploy.yaml"]
  www --> dep
```

## Trying it
```bash
git clone https://github.com/flutter/website.git
dart pub get
dart run dash_site serve
```

## Cost and gotchas
The latest stable version of Flutter is needed; link checking requires the Firebase CLI.

## What it is not
Not the Flutter framework nor its API documentation, which lives in `flutter/flutter`.

## Alternatives
None named in the README.

## For you
Ignore it; only the synchronisation of testable code excerpts deserves a glance for your own documentation.
