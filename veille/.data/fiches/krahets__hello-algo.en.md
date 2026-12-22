# krahets/hello-algo

> **Introductory book** on data structures and algorithms, illustrated and runnable, for beginners.

## The problem
Algorithm textbooks are abstract: without animation or code to run, the inner workings stay fuzzy.

## What it actually does
A book with animated explanations and examples in about a dozen languages, including Python, Java, C++ and Go.
Chapters: complexity, arrays, stacks, trees, hashing, heaps, sorting, searching, graphs, dynamic programming, backtracking.
The README is in Chinese and translation is open to contributions.

## How it is wired
```mermaid
flowchart TD
  reader(("Reader")) --> codes["codes/"]
  codes --> complexity["chapter_computational_complexity"]
  codes --> tree["chapter_tree"]
  codes --> sorting["chapter_sorting"]
  codes --> graph_["chapter_graph"]
  tree --> utils["common.hpp"]
```

## Trying it
No documented command in the README: the sources run directly, with no procedure given.

## Cost and gotchas
Free. A license exists but GitHub does not identify it: read it before reusing diagrams or code.

## What it is not
Not a production algorithm library nor a machine learning course. The level is deliberately beginner.

## Alternatives
No alternative repository named in the README.

## For you
Good material for reviewing a specific structure with its Python examples, or for handing to a beginner; nothing about AI.
