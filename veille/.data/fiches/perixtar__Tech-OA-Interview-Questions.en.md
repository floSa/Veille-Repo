# perixtar/Tech-OA-Interview-Questions

> **Question bank** of technical tests and interviews by company, for candidates.

## The problem
Preparing for an interview without knowing what a company asks scatters effort.
Exercise reports are spread around.

## What it actually does
Sorts questions by company and format: coding, SQL, system design, low-level design, AI-assisted coding.
Orders by freshness, with recency markers.
Python scripts regenerate the pages.
Practice links point to an external site.

## How it is wired
```mermaid
flowchart TD
  A["README.md"] --> B["question-bank/page-2.md"]
  A --> E["formats/system-design.md"]
  A --> F["formats/ai-coding.md"]
  J["question_bank_pages.py"] --> B
  K["sync-practice-formats.py"] --> E
  L["refresh-freshness.py"] --> A
```

## Trying it
No documented command: you browse the tables on GitHub.

## Cost and gotchas
Free to read; practice goes through fastprep.io, whose terms are not documented here.
No licence declared.

## What it is not
Not official problem statements: the provenance cannot be verified.
No solutions in the repository according to the README.

## Alternatives
not documented in the README.

## For you
Worth watching if you are preparing for interviews: ML and LLM design topics appear there, to be taken as indicative.
