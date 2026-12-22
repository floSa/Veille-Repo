# williamfiset/Algorithms

> **Java implementations** of algorithms and data structures, with videos, for learning or reviewing.

## The problem
Understanding an algorithm from pseudocode alone is hard; you need clear, runnable code.

## What it actually does
Range structures, dynamic programming, graphs, geometry, linear algebra, math, sorting and strings, with complexities, tests, slides and videos for many of them.

## How it is wired
```mermaid
flowchart TD
  M["MODULE.bazel"] --> B["BUILD.bazel"]
  B --> S["src/main"]
  B --> T["src/test"]
  T --> S
  SL["slides/"] --> S
  AG[".claude/SKILL.md"] --> S
```

## Trying it
```bash
bazel run //src/main/java/com/williamfiset/algorithms/search:BinarySearch
bazel test //src/test/...
```

## Cost and gotchas
Free under MIT. JDK 8+ and Bazel (or the JDK alone); Java is not in the list of prerequisites. Two geometry computations are marked as untested.

## What it is not
Not a production library: the goal is educational.

## Alternatives
Not documented.

## For you
Keep an eye on it as interview review material, transposing to Python.
