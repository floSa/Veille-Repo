# byoungd/English-level-up-tips

> **Bilingual open book** for learning: English, using AI, projects and life balance.

## The problem
Learners pile up resources and plans without moving to verifiable action.

## What it actually does
Markdown chapters and worksheets built around a loop: problem, baseline, small task, evidence, new test.
Covers English skills, learning with AI, starting an activity and personal recovery.
Scripts generate EPUB and PDF, VitePress builds the site.

## How it is wired
```mermaid
flowchart TD
  zh["docs/threads"] --> vp["docs/.vitepress/config.mts"]
  en["docs/en"] --> vp
  templates["docs/templates"] --> sync["sync-worksheets.mjs"]
  zh --> epub["build-epub.mjs"]
  zh --> pdf["build-pdf.py"]
  check["check-content.mjs"] --> zh
```

## Trying it
No command documented: read online or download the EPUB/PDF.

## Cost and gotchas
Free, but the text is under CC BY-NC 4.0 (no commercial use), only the code is under MIT. The author runs a company and mentions its offering.

## What it is not
Not a validated method nor medical or legal advice. A large part is personal narrative.

## Alternatives
No alternative repository named in the README.

## For you
Too general and personal for a technical profile; only the English assessment sheets could be of occasional use.
