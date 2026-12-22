# r-lib/tree-sitter-r

> **R grammar for tree-sitter**, for editors and R code analysis tools.

## The problem
Parsing R code incrementally requires a formal grammar.
Regular expressions are not enough.

## What it actually does
Compiles `grammar.js` into a C parser with an external scanner.
Produces node types and highlighting, scope and tag queries.
Exposes the parser to Rust, Node, Python, Go, Swift and R.
Tests the grammar on a corpus.

## How it is wired
```mermaid
flowchart TD
  G["grammar.js"] --> P["src/parser.c"]
  S["src/scanner.c"] --> P
  G --> N["node-types.json"]
  P --> R["bindings/r"]
  P --> PY["bindings/python"]
  Q["queries/highlights.scm"] --> P
```

## Trying it
No command documented: R packages, Rust crate and npm package available.

## Cost and gotchas
Free. The npm package is still under the name `@davisvaughan/tree-sitter-r`.
In R, you also need the tree-sitter bindings package.

## What it is not
Not an interpreter nor a linter.
`]]` separated by spaces or comments is not accepted, unlike in R.

## Alternatives
None cited in the README.

## For you
Watch: useful if you chunk or analyze R code, for example for RAG over code, otherwise irrelevant.
