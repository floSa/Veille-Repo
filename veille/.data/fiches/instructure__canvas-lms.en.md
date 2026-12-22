# instructure/canvas-lms

> **Online course management platform** (LMS) for educational institutions.

## The problem
Managing an institution's courses, assignments, grades and files with separate tools quickly becomes unmanageable.

## What it actually does
Courses and enrollments, assignments, quizzes, submissions and peer review.
Gradebook assembled from targeted queries.
File management and preview, accessibility checks.
LTI integrations with external tools and activity reports.

## How it is wired
```mermaid
flowchart TD
  INS["Instructor"] --> GB["useGradebookQuery.tsx"]
  GB --> SUB["submissions_controller.rb"]
  GB --> ASS["controllers/quizzes"]
  PRE["usePreviewHandler.ts"] --> GET["useGetFile.ts"]
  GET --> API["files_controller.rb"]
  PV["useQueryPageViewsPaginated.ts"] --> FMT["utils.tsx"]
```

## Trying it
No command documented in the README: it points to the wiki (Quick Start and Production Start).

## Cost and gotchas
Free, under AGPL-3.0. Real requirement: a Ruby application with a React front end, to host and operate yourself.

## What it is not
It is not a tool you install in one command for a few students.
The README describes neither architecture nor prerequisites.

## Alternatives
None named in the README.

## For you
Skip: school institution software, outside the scope of data, AI and MLOps.
