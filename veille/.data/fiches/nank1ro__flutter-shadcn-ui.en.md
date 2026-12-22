# nank1ro/flutter-shadcn-ui

> **Port of the shadcn/ui components for Flutter application developers.**

## The problem
Flutter's default components impose a Material or Cupertino style.
Reproducing shadcn/ui means rewriting everything.

## What it actually does
Customisable widgets, wrapped by `ShadApp` for theming.
A large share of the components is done; a few are missing (Data Table, Carousel, Pagination).
Skills for coding agents are provided.

## How it is wired
```mermaid
flowchart TD
  ent["lib/shadcn_ui.dart"] --> src["lib/src/"]
  src --> app["app.dart : ShadApp"]
  ex["example/"] --> ent
  pg["playground/"] --> ent
  gen["generate_skills.dart"] --> sk["SKILL.md"]
  tst["test/src/"] --> src
```

## Trying it
```bash
npx skills add nank1ro/flutter-shadcn-ui
```

## Cost and gotchas
Free; a Flutter project is required.
The command to add the package is not written in the README.

## What it is not
It is not the original React library.
Coverage is not complete.

## Alternatives
- shadcn_flutter: another port, named in the FAQ.

## For you
Skip it: Flutter mobile UI, outside the data / AI scope unless you are building such an application.
