# Codensity30/Strivers-A2Z-DSA-Sheet

> **Collection** of C++ solutions to Striver's algorithms sheet, to prepare for interviews.

## The problem
Following the A2Z sheet without organized answer keys forces you to look up each solution elsewhere.

## What it actually does
One folder per topic, split by difficulty.
Each file gives the problem statement, approach, C++ code and complexities.
The order goes from arrays to graphs, dynamic programming and tries.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> ARR["01.Arrays"]
  ARR --> BS["02.Binary Search"]
  ARR --> REC["05.Recursion"]
  REC --> DP["14. Dynamic Programming"]
  BT["11. Binary Trees"] --> GR["13. Graphs"]
  GR --> DP
```

## Trying it
No run command documented; the files are read directly.

## Cost and gotchas
Free. With no declared license, reuse of the code is not authorized by default.

## What it is not
Not Striver's official sheet nor a course.
The solutions are not validated by any announced tests.

## Alternatives
Not documented in the README.

## For you
Skip it unless you are preparing for algorithm interviews, the solutions being in C++ rather than the usual working language in data.
