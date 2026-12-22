# TheAlgorithms/JavaScript

> **Collection** of algorithms and data structures in JavaScript, for educational purposes, with tests.

## The problem
Understanding a sort or a graph from theory alone is hard.
Readable, tested implementations help in moving to code.

## What it actually does
Themed folders: sorts, search, dynamic programming, graphs, ciphers, mathematics.
Vitest tests accompany the implementations.
`DIRECTORY.md` serves as an index and a wiki explains several algorithms.
The README states there is no API stability guarantee.

## How it is wired
```mermaid
flowchart TD
  V["vitest.config.ts"] --> A["Sorts"]
  V --> S["Search"]
  D["Data-Structures"] --> S
  A --> S
  M["Maths"] --> C["Conversions"]
  H["Hashes"] --> I["DIRECTORY.md"]
```

## Trying it
No command documented in the README: you read the files and consult the contribution guidelines.

## Cost and gotchas
Free. GPL-3.0 license: copying code into a proprietary project imposes its conditions.
314 open issues in the catalog.

## What it is not
Not a production library: the authors advise against these implementations for performance and security.
Not a package to install as a dependency.

## Alternatives
- Other TheAlgorithms repositories: same principles in other languages.

## For you
Useful for revising before an interview, of no interest as a dependency in data or AI, especially in JavaScript.
