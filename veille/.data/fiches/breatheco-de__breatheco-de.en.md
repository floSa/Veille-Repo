# breatheco-de/breatheco-de

> **Generator** of online and PDF résumés for 4Geeks students, from YAML files.

## The problem
A school has to produce consistent résumés for each student without laying them out one by one.

## What it actually does
The README contains only a title.
Based on the code, Gatsby reads the YAML files in `site/resumes`.
It generates the pages with the `online-cv` and `pdf` templates, styled with SCSS themes.

## How it is wired
```mermaid
flowchart TD
  A["site/resumes/example.yml"] --> E["site/gatsby-node.js"]
  D["site/gatsby-config.js"] --> E
  E --> G["templates/online-cv"]
  E --> I["templates/pdf"]
  G --> H["styles/skins"]
```

## Trying it
No documented command.

## Cost and gotchas
Free but unlicensed: reuse not permitted by default.
The repository contains student data and has not moved since July 2025.

## What it is not
Neither a course nor a résumé generator for the public.

## Alternatives
None named in the README.

## For you
Skip: a school's internal tool, with no license or documentation.
