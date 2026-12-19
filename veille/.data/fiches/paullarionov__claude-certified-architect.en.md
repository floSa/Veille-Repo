# paullarionov/claude-certified-architect

> Study guide and practice questions for the Claude certifications, an unofficial community project.

## The problem
Preparing for a Claude certification exam means gathering documentation, exercises and practice questions that are scattered around.

## What it actually does
A study guide for the Architect Foundations exam (CCAR-F) in 18 languages (Markdown, PDF, EPUB), 60 online practice test questions and Anki decks, plus practice questions for five exams. It also links to the free Anthropic Academy courses. The questions are written from the public documentation, not taken from an exam.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  G["guide_en.md, guide_fr.md, ..."] --> F["PDF + EPUB"]
  G --> T["Test en ligne (60 questions)"]
  G --> A["Deck Anki"]
  T --> DOC["Documentation Anthropic"]
```

## Trying it
No documented command: open `guide_en.md` (or `guide_fr.md`) in the repository, or take the online test pointed to in the README.

## Cost and gotchas
The repository is free, but the exam costs 99 to 175 dollars and registration is reserved for Claude Partner Network members (according to the README). No license declared: reuse is not guaranteed.

## What it is not
Not affiliated with or validated by Anthropic. It is not a certificate: it only prepares for the exam. Fees and formats are those of the README as of December 2026.

## Alternatives
Free Anthropic Academy courses: listed in the README, the official source to prefer for reference content.

## For you
Worth watching: useful to structure revision on the API, MCP and Claude Code if you are aiming for the certification, with no official value in itself.
