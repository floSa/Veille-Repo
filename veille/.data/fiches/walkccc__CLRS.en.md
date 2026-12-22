# walkccc/CLRS

> **Written solutions** to the exercises of Introduction to Algorithms, third edition, for students.

## The problem
Cormen's textbook offers many exercises without answers. Practising alone becomes difficult.

## What it actually does
One Markdown file per section and per problem, with formulas in KaTeX.
MkDocs and the Material theme turn it into a site readable on mobile.
Scripts check the formulas, the format and the commit messages.
Contributions from many people, reviewed by the author.

## How it is wired
```mermaid
flowchart TD
  MK["mkdocs.yml"] --> IDX["docs/index.md"]
  IDX --> C1["docs/Chap01"]
  IDX --> C15["docs/Chap15"]
  MK --> KJ["docs/js/katex.js"]
  CM["check_math.py"] --> C15
  AG["AGENTS.md"] --> SK["skills/triage"]
```

## Trying it
No command documented: see the published site.

## Cost and gotchas
Free. The solutions are almost complete, not entirely, and the repository has issues about their correctness. The author rewrites history, so an old fork has to be redone.

## What it is not
It is neither the book nor a course. It is not an official answer key from the authors, and the fourth edition is not covered.

## Alternatives
No alternative named in the README.

## For you
Useful as an answer key for revising algorithms before an interview, provided you check the proofs, as the work is collaborative and unofficial.
