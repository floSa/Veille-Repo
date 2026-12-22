# rdpeng/ProgrammingAssignment2

> **R exercise** from a Coursera course on caching a matrix inverse computation.

## The problem
Recomputing the inverse of an unchanged matrix in a loop wastes time.

## What it actually does
The assignment shows a mean cache using the `<<-` operator, then asks you to write `makeCacheMatrix` and `cacheSolve`. You submit your forked repo, graded by peers.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> CM["cachematrix.R"]
  CM --> MK["makeCacheMatrix"]
  CM --> CS["cacheSolve"]
  MK --> CA["cache de l'inverse"]
  CS --> CA
```

## Trying it
No command documented; fork the repo then complete `cachematrix.R`.

## Cost and gotchas
Requires R and a GitHub account. The large number of open issues probably comes from students.

## What it is not
Not a caching library: a fill-in-the-blanks assignment. Its popularity only reflects the number of people enrolled in the course.

## Alternatives
None cited in the README.

## For you
Skip: a beginner exercise on lexical scoping, with no production use.
