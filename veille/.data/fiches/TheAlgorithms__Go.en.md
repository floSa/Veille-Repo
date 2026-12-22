# TheAlgorithms/Go

> **Educational collection of algorithms** written in Go, for learning or revising.

## The problem
Finding a readable, tested implementation of a classic algorithm in Go takes time.

## What it actually does
One folder per theme: sorting, search, dynamic programming, graphs, mathematics, ciphers, hashing, strings.
A separate folder gathers the data structures.
Each file has its test next to it; `go.mod` and `.golangci.yml` set the module and linting.

## How it is wired
```mermaid
flowchart TD
  GM["go.mod"] --> ALGO["dossiers d'algorithmes"]
  GL[".golangci.yml"] --> ALGO
  GP["graph"] --> HP["structure/heap"]
  SG["strings"] --> TR["structure/trie"]
  DY["dynamic"] --> MT["math"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free, under MIT. You need Go to run the code. The implementations are educational, not optimized.

## What it is not
Not a production library: some algorithms say so themselves (dynamic array for educational purposes, exponential recursions).
Several functions have no description.

## Alternatives
- TheAlgorithms/Python: the same approach in Python, closer to a data profile.

## For you
Skip it unless you are learning Go, since for revising algorithms the same organization's Python version serves you better.
