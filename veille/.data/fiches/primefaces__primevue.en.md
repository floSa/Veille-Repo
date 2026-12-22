# primefaces/primevue

> Vue **UI components**, for which this repository now only receives security fixes.

## The problem
Building Vue tables, forms and dialogs by hand takes a long time.

## What it actually does
Monorepo of components, themes, icons and forms, built with Rollup.
Active development continues under PrimeUI.
Existing MIT versions remain MIT.

## How it is wired
```mermaid
flowchart TD
  CO["packages/core"] --> PV["packages/primevue"]
  TH["packages/themes"] --> PV
  IC["packages/icons"] --> PV
  FM["packages/forms"] --> PV
  PV --> SH["apps/showcase"]
  PV --> VO["apps/volt"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
MIT versions free; PrimeUI's model is not detailed here. Issues are read-only.

## What it is not
Not a project abandoned on security, but with no new features here.
Not intended for any framework other than Vue.

## Alternatives
PrimeUI: the designated successor where development continues.

## For you
Skip it: do not start a new project on a repository at the end of development.
