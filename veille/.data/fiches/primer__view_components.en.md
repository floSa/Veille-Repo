# primer/view_components

> Ruby on Rails components of GitHub's Primer design system, now in maintenance.

## The problem
Reproducing a design system's UI elements by hand in Rails creates discrepancies and duplication.

## What it actually does
Ruby gem of Primer components, forms and utilities.
Previews and a demo application to document and test.
A Thor generator creates new components.

## How it is wired
```mermaid
flowchart TD
  CMP["app/components"] --> LIB["lib/primer"]
  FRM["app/forms"] --> CMP
  PRV["previews/primer"] --> CMP
  DEM["demo"] --> PRV
  GEN["component_generator.thor"] --> TPL["templates"]
  TPL --> CMP
```

## Trying it
No documented command.

## Cost and gotchas
You need Ruby on Rails. Since February 2026, only security, dependencies and critical bugs are handled; before 1.0, patch releases may break things.

## What it is not
It is no longer an evolving project: GitHub recommends Primer React internally and forking for others.

## Alternatives
No repository named; the README recommends Primer React.

## For you
Skip it: an end-of-life Rails UI library, unrelated to data or AI.
