# loong/go-concurrency-exercises

> **Practical exercises** on concurrency patterns in Go, to learn by coding.

## The problem
Reading the documentation on goroutines and channels is not enough to know how to use them in a concrete case.

## What it actually does
Six challenges: rate-limiting a crawler, producer-consumer, race condition on a cache, time limit, graceful shutdown on SIGINT, session cleanup. You only modify `main.go`; mocks are provided and some folders have tests. `AGENTS.md` files and skills guide a coding agent to act as tutor.

## How it is wired
```mermaid
flowchart TD
  A["AGENTS.md"] --> B[".agents/skills/take-exercise"]
  A --> C["exercises.json"]
  C --> D["0-limit-crawler/main.go"]
  D --> E["mockfetcher.go"]
  F["2-race-in-cache/main.go"] --> G["mockdb.go"]
  F --> H["check_test.go"]
```

## Trying it
After editing `main.go` in an exercise folder:
```bash
go test
```

## Cost and gotchas
Go installation required. The licence is not identified by GitHub: read it before reusing. Not every exercise necessarily has a test.

## What it is not
Not a course: no detailed theory or solutions to copy. It does not cover all of Go, only a few concurrency patterns.

## Alternatives
None cited in the README.

## For you
Skip it unless you are learning Go: the language is rarely used in data, even if the agent-guided format is an idea worth noting.
