# ionic-team/ionic-framework

> **Web components to create mobile applications and PWAs from a single codebase.**

## The problem
Maintaining a mobile application and a web version doubles the interface work.

## What it actually does
The core is written as Web Components in `core`.
Angular, React and Vue packages wrap these components.
Migration guides accompany major versions, and demo applications serve as a starting point.

## How it is wired
```mermaid
flowchart TD
  CORE["core/src"] --> ANG["packages/angular"]
  CORE --> REACT["packages/react"]
  CORE --> VUE["packages/vue"]
  REACT --> RR["packages/react-router"]
  REL["scripts/release.sh"] --> ANG
  DOC["docs"] --> CORE
```

## Trying it
No command documented in the README: it points to the getting-started documentation.

## Cost and gotchas
Free. Migrations between major versions (from v3 to v8) are to be planned for.

## What it is not
It is not a native engine: the interface relies on web technologies.
Ionic versions 1 to 3 live in other repositories.

## Alternatives
None named in the README.

## For you
Skip: mobile application development, outside the data and MLOps core.
