# SAP/styleguides

> SAP's code style **guides**, mainly for ABAP developers.

## The problem
The same result can be written in many ways, with very uneven readability and robustness.

## What it actually does
Gathers Clean ABAP and an ABAP code review guide.
Clean ABAP exists in several languages, including French, with a cheat sheet and subsections.
The guides evolve continuously, without a published version, and applying them is optional.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> C["CleanABAP.md"]
  R --> V["ABAPCodeReview.md"]
  C --> FR["CleanABAP_fr.md"]
  C --> CS["CheatSheet.md"]
  C --> S["sub-sections"]
  S --> E["Exceptions.md"]
```

## Trying it
No command documented. Read the guides on GitHub.

## Cost and gotchas
Free. The README announces free reuse, even commercial, with attribution and indication of changes.

## What it is not
Not a linter nor an enforced rule.
Nothing on Python or analytical SQL.

## Alternatives
None named in the README.

## For you
Skip outside an SAP environment: the advice targets ABAP, not Python or data pipelines.
