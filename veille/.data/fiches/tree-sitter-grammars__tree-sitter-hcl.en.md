# tree-sitter-grammars/tree-sitter-hcl

> **tree-sitter grammar** for HCL and Terraform, for editors and analysis tools.

## The problem
Parsing Terraform files incrementally requires a real parser.

## What it actually does
Compiles the grammar, with a Terraform dialect, into a C parser completed by a scanner.
Exposes Rust, Node, Go, Python and C bindings.
The README reports 1892 real files parsed without failure.

## How it is wired
```mermaid
flowchart TD
  MK["make_grammar.js"] --> GJS["grammar.js"]
  GJS --> PC["src/parser.c"]
  SC["src/scanner.c"] --> PC
  PC --> PY["bindings/python"]
  PC --> GO["bindings/go"]
  COR["test/corpus"] --> GJS
```

## Trying it
```bash
nix-shell --run 'tree-sitter test'
```

## Cost and gotchas
Free; Nix recommended for development.
The success rate applies to the repository's corpus, not to every possible file.

## What it is not
Not a Terraform validator: no semantic checking.
Not a formatter.

## Alternatives
None cited in the README.

## For you
Watch: useful for chunking Terraform code in a RAG or an infrastructure check.
