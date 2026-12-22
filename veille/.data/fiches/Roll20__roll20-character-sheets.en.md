# Roll20/roll20-character-sheets

> **The community character sheets used by the Roll20 virtual tabletop.**

## The problem
Every role-playing game has its own sheet, and everyone recreating them separately multiplies duplicates.

## What it actually does
Gathers more than 800 sheets, one per folder, in HTML, CSS, preview image and `sheet.json`.
Some are compiled from pug, stylus or scss.
Pull requests are reviewed at least weekly and published on Roll20.
Translations through Crowdin.

## How it is wired
```mermaid
flowchart TD
  SRC["Ironsworn/src"] --> HTML["Ironsworn/Ironsworn.html"]
  SRC --> CSS["Ironsworn/Ironsworn.css"]
  APP["approved.yaml"] --> HTML
  CO["CODEOWNERS.json"] --> APP
  CW["crowdin.yml"] --> TR["Ironsworn/translations"]
  MK["Makefile"] --> SRC
```

## Trying it
```bash
gh pr create --template new_sheet.md
```

## Cost and gotchas
AI policy: code may be generated, but text and artwork must be human.

## What it is not
It is not a standalone application: the sheets are only usable on Roll20.

## Alternatives
None named in the README.

## For you
Skip, unless you are curious about an AI-assisted contribution policy, since this is game content.
