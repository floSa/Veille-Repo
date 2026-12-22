# flutter/samples

> **Collection of Flutter examples** illustrating good practice, for mobile and web developers.

## The problem
Documentation alone does not show how to assemble navigation, tests or native integration in real code.

## What it actually does
Each folder is an independent runnable application: animations, forms, navigation, shaders, integration into native or web applications, and `compass_app` in MVVM architecture with a Dart server.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> N["navigation_and_routing"]
  R --> A["add_to_app"]
  R --> P["platform_channels"]
  R --> C["compass_app"]
  C --> S["serveur compass"]
  CI["tool/"] --> C
```

## Trying it
In an example's folder:
```bash
flutter run
```

## Cost and gotchas
Free, licence to be checked. You need to install Flutter; the add-to-app examples have native prerequisites, and dynamic_theme relies on the Gemini API.

## What it is not
Neither a single application nor a library to import: teaching excerpts.

## Alternatives
Not documented.

## For you
Ignore it unless you have a Flutter mobile project, since nothing in it touches data or MLOps.
