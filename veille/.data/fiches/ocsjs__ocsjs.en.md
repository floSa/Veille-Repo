# ocsjs/ocsjs

> **Userscript** that automates Chinese online courses and answers the questions, for students.

## The problem
Course platforms impose repetitive viewing and quizzes.
The script aims to do them in the student's place.

## What it actually does
A script per platform calls the core worker, which solves each question with the suitable resolver.
The answers come from a wrapper around external sources.
A font decryptor reads obfuscated text.

## How it is wired
```mermaid
flowchart TD
  B["scripts/src/projects/cx.ts"] --> W["core/worker/worker.ts"]
  Z["scripts/src/projects/zhs.ts"] --> W
  W --> Q["core/worker/question.resolver.ts"]
  Q --> R["core/worker/resolvers"]
  Q --> A["core/answer-wrapper"]
  Z --> F["scripts/src/utils/font-decrypt"]
```

## Trying it
No documented command. The README points to https://docs.ocsjs.com.

## Cost and gotchas
Free script; the possible cost of the answer sources is not documented.
Using it probably breaches the rules of the platforms and of the institution: risk of sanction.

## What it is not
Not a learning tool: it bypasses the work required.
The README is two lines long and documents nothing about reliability.

## Alternatives
None named in the README.

## For you
Skip: a cheating tool on Chinese platforms, of no use in data or AI work.
