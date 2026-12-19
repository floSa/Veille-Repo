# serhii-londar/open-source-mac-os-apps

> List of open-source macOS applications sorted by category, for finding a tool or a project to contribute to.

## The problem
Finding quality free Mac applications scattered across GitHub means searching category by category.

## What it actually does
Catalogue of 1,450 applications in 53 categories (AI, audio, development, editors, security, etc.), with a one-line description and the languages used (Swift 814, TypeScript 241, Rust 215). A Telegram channel announces new entries. The README provided is truncated in the middle of the Audio category.

## How it is wired
Simplified diagram based on the fiche, no diagram supplied.

```mermaid
flowchart TD
  L["README de la liste"] --> S["Statistiques"]
  L --> T["Table des matières : 53 catégories"]
  T --> AI["Catégorie IA : 25 apps"]
  T --> AU["Catégorie Audio : 136 apps"]
  AI --> APP["Ligne : nom, description, langages"]
```

## Trying it
No documented command: open the README and browse the categories.

## Cost and gotchas
Free, CC0. The quality, licence and maintenance of each listed application are not verified by the list.

## What it is not
Not an app store nor a quality ranking: each entry is a presentation line without evaluation.

## Alternatives
No alternative named in the README.

## For you
Watch: the AI section lists tools for coding agents and local dictation on Mac, useful for tool watching.
