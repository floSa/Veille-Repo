# cncf/mentoring

> CNCF mentoring resources, for mentors and cloud native beginners.

## The problem
Getting into cloud native projects is hard without support or a framework.

## What it actually does
It describes the LFX, Google Summer of Code and Outreachy programmes, with their history.
Guides are addressed to mentors and mentees.
Node scripts prepare the terms and the tracking board.

## How it is wired
```mermaid
flowchart TD
  rd["README.md"] --> men["mentors/README.md"]
  rd --> mte["mentees/README.md"]
  rd --> lfx["lfx-mentorship"]
  terms["terms.yml"] --> sc["scaffold-term.js"]
  sc --> lfx
```

## Trying it
No command documented.

## Cost and gotchas
Free; taking part means applying to the programmes according to their calendars.

## What it is not
Not a technical course on Kubernetes.
Not software to deploy.

## Alternatives
None named in the README.

## For you
Skip unless you want to mentor or be mentored: there is no MLOps tool here.
