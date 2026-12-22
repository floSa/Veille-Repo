# ginnnnnncc/GinsMooc

> **Cheating extension** that supplies answers to the assessments of the Chinese university MOOC platform.

## The problem
Students struggle to answer quizzes and grade their peers on time. The extension automates these steps.

## What it actually does
Queries an answer service for multiple-choice, true/false, fill-in-the-blank and short-answer questions, on quizzes, assignments and exams. Automatically grades and comments on peer assignments. A Vue site also displays the questions.

## How it is wired
```mermaid
flowchart TD
  MF["manifest.json"] --> MN["extension/src/main.ts"]
  MN --> MO["plugins/mooc.ts"]
  MO --> AA["plugins/apiAccess.ts"]
  RT["src/router/index.ts"] --> VW["views/MoocTest.vue"]
  VW --> SC["SingleChoice.vue"]
  AA --> VW
```

## Trying it
No documented command: download the release, unzip it and load it in developer mode in Edge or Chrome.

## Cost and gotchas
Free, dependent on a remote service. Using this tool during an exam is academic fraud. SPOC courses are not supported.

## What it is not
It is not a learning tool. Course updates are manual, on request, by a single author, and no license is declared.

## Alternatives
None cited in the README.

## For you
Skip: assessment fraud, no license and no technical value to reuse.
