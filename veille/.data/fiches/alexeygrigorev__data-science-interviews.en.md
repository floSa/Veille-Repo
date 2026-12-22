# alexeygrigorev/data-science-interviews

> **Data science interview questions with community answers**, for candidates and recruiters.

## The problem
Preparing for an interview without a structured list leaves gaps in both theory and practice.

## What it actually does
`theory.md` covers linear models, trees, neural networks; `technical.md` covers SQL, Python and coding.
`contrib/probability.md` adds probability, `awesome.md` adds resources.
Published as a Jekyll site.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> TH["theory.md"]
  RD --> TEC["technical.md"]
  RD --> PRB["contrib/probability.md"]
  RD --> AW["awesome.md"]
  LAY["_layouts/default.html"] --> TH
```

## Trying it
Nothing to install, no documented command: read the Markdown files.

## Cost and gotchas
Free, CC-BY-4.0 with attribution.
The answers come from contributors: check them before reciting them.

## What it is not
It is not a course, nor a complete question bank.
Some questions may remain unanswered, and MLOps is not highlighted.

## Alternatives
No alternative named in the README.

## For you
Watch: a good quick review of the basics before an interview, to be cross-checked against a reference source.
