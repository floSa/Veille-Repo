# QSCTech/zju-icicles

> **Sharing of course materials** from Zhejiang University, by and for its students.

## The problem
Past exams, textbooks and advice pass from hand to hand and get lost from one cohort to the next.

## What it actually does
Sorts past exams, study sheets, assignments and guides by subject, mostly for computer science.
Accepts contributions by PR or issue.
`mkdocs.yml` and `update.py` are used to generate a browsing site.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> MK["mkdocs.yml"]
  UP["update.py"] --> MK
  MK --> S["cours système"]
  MK --> L["cours logiciel et données"]
  L --> ML["机器学习-图灵"]
```

## Trying it
No command documented: you browse the folders.

## Cost and gotchas
Free but large. Contributions are under CC BY-NC-SA; other documents remain their authors'.

## What it is not
Not a freely reusable or verified resource: everyone judges its relevance. Content in Chinese and specific to one university.

## Alternatives
None named in the README.

## For you
Skip: material specific to a Chinese curriculum, with mixed rights.
