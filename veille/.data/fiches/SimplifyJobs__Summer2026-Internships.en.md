# SimplifyJobs/Summer2026-Internships

> **The same team's tech internship repo, whose README now announces summer 2027.**

## The problem
Tracking internship openings across dozens of companies takes time.

## What it actually does
The list is produced by Python scripts from GitHub submissions.
Listings are sorted, formatted then written into the README files, with past editions in `archived/`.
The supplied README carries the content of the 2027 edition.

## How it is wired
```mermaid
flowchart TD
  I["Issues"] --> G["github.py"]
  G --> CMD["commands.py"]
  CMD --> L["listings.py"]
  L --> CAT["category.py"]
  CAT --> GEN["readme_generator.py"]
  GEN --> R["README.md"]
  GEN --> O["README-Off-Season.md"]
```

## Trying it
No command documented: you browse the list.

## Cost and gotchas
Free, with links to Simplify's services.
The repo name no longer matches the season displayed: it duplicates the 2027 repo.

## What it is not
It is not a clean archive of the 2026 listings.
No licence is declared.

## Alternatives
No alternative repo named in the README.

## For you
Skip: a duplicate of the 2027 list, with no value of its own for a data profile already employed.
