# academind/react-complete-guide-course-resources

> Code, snapshots and slides of Academind's React course, for its students.

## The problem
Following a video course without a reference means copying the code from the screen. A mistake becomes hard to locate.

## What it actually does
It files code snapshots (start, steps, end) by section in `code`. The files attached to the lectures are in `attachments`, the slides in `other`. Each snapshot runs separately so you can compare with your own work. The snapshots come from the course recordings.

## How it is wired
Simplified from the diagram provided.
```mermaid
flowchart TD
  R["README.md"] --> C["code"]
  R --> A["attachments"]
  R --> O["other/course-update-guide-udemy.md"]
  C --> RT["code/21 Routing"]
  A --> AR["attachments/21 Routing"]
  RT --> AR
```

## Trying it
In a snapshot's folder:
```bash
npm install
npm run dev
```

## Cost and gotchas
The repository is free, the course not necessarily. No declared licence: no explicit right of reuse.

## What it is not
It is neither a standalone tutorial nor a project template. Without the videos, the code lacks explanations.

## Alternatives
None named in the README.

## For you
Skip it: front-end course material without a licence, useful only if you are taking this course.
