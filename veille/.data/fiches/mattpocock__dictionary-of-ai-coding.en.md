# mattpocock/dictionary-of-ai-coding

> A **plain-English glossary** of AI-assisted coding vocabulary, for developers.

## The problem
Unexplained jargon: you understand neither the bills, nor context degradation, nor differences in behaviour.

## What it actually does
Defines model, parameters, inference, token, prefix cache, harness, request to the provider.
Each entry explains the mechanism, its practical consequences and a short usage dialogue.
A TypeScript script assembles the README from one file per term.

## How it is wired
```mermaid
flowchart TD
  dict["dictionary/"] --> gen["internal/generate-readme.ts"]
  cur["internal/Curriculum.md"] --> gen
  tpl["internal/README.template.md"] --> gen
  gen --> readme["README.md"]
  hook[".husky/pre-commit"] --> readme
```

## Trying it
Nothing to install: the text is read in the README. To regenerate it, the header says:
```bash
npm run generate
```

## Cost and gotchas
Free to read. No licence detected: reuse of the text is not explicitly authorised.

## What it is not
It is neither a tool nor a machine learning course: it is aimed at the use of coding agents.
The README also points to the author's newsletter.

## Alternatives
None named in the README.

## For you
Keep it at hand to explain tokens, cache and harness to a team; you probably already know the essentials.
