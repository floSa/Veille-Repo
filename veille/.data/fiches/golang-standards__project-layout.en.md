# golang-standards/project-layout

> **A proposed folder layout for large Go applications.**

## The problem
Without convention, a growing Go project accumulates hidden dependencies and badly organised code.
Each team reinvents its organisation.

## What it actually does
The repository describes usual folders: `/cmd`, `/internal`, `/pkg`, `/api`, `/configs`, `/build`, `/deployments`, `/test`, `/docs`.
It explains their role and what is better avoided, such as `/src`.
You clone it, keep what is useful and delete the rest.

## How it is wired
```mermaid
flowchart TD
  CMD["/cmd"] --> APP["/internal/app"]
  APP --> IPKG["/internal/pkg"]
  APP --> PKG["/pkg"]
  API["/api"] --> APP
  CONF["/configs"] --> CMD
  BUILD["/build"] --> DEP["/deployments"]
```

## Trying it
No documented installation command; the README advises starting by formatting and analysing your code with `gofmt` and `staticcheck`.

## Cost and gotchas
Free. The README itself considers this structure excessive for learning or a prototype.

## What it is not
It is not an official standard of the Go team.
Neither a framework nor an architecture guide: it does not cover Clean Architecture, for example.

## Alternatives
- The "Organizing a Go module" page of the official documentation, cited by the README, is preferable for getting started.

## For you
Skip as long as you do not write services in Go; even then, start from the official documentation and a single `main.go`.
