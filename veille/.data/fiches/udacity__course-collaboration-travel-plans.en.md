# udacity/course-collaboration-travel-plans

> **Exercise repository** for a Udacity course on Git collaboration, built around travel destinations.

## The problem
Learning to contribute with Git requires a repository to practise on.
The README says nothing more.

## What it actually does
An `index.html` page with a stylesheet lists destinations to visit.
The JavaScript folder contains only an empty file.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> IDX["index.html"]
  IDX --> CSS["css/app.css"]
  IDX --> JS["js/.gitkeep"]
  GI[".gitignore"] --> IDX
```

## Trying it
No documented command.

## Cost and gotchas
Free. No licence declared, so no explicit right of reuse.

## What it is not
Not a usable travel application. The stars and open issues most likely come from the course's students.

## Alternatives
None cited in the README.

## For you
Skip, since it is exercise material with no code or method to reuse.
