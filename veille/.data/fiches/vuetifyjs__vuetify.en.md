# vuetifyjs/vuetify

> UI **component library** for Vue applications.

## The problem
Building consistent forms, tables and menus by hand takes time.

## What it actually does
Judging from the code: a monorepo with the component library, directives and composables, the documentation site and an API generator.

## How it is wired
```mermaid
flowchart TD
  I["infrastructure monorepo"] --> V["packages/vuetify"]
  I --> D["packages/docs"]
  I --> A["packages/api-generator"]
  V --> D
  A --> D
  B["scripts"] --> V
```

## Trying it
No command documented in the provided README.

## Cost and gotchas
Assumes a Vue project. The licence is not recognised by GitHub: read it before use.

## What it is not
Not a complete application framework. The provided README is reduced to a path: this sheet is based on the architecture.

## Alternatives
None named in the README.

## For you
Skip: useful only for a Vue front end, rare in data or MLOps work.
