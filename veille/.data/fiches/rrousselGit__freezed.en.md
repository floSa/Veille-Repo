# rrousselGit/freezed

> **Dart code generator** for Flutter developers who write data classes.

## The problem
Writing Dart data classes by hand is repetitive.

## What it actually does
`freezed_annotation` provides the annotations.
`freezed` generates the corresponding code.
`freezed_lint` adds analysis rules; benchmarks measure the generator.

## How it is wired
```mermaid
flowchart TD
  FZ["packages/freezed"] --> FA["freezed_annotation"]
  FL["freezed_lint"] --> FA
  BL["benchmarks/lib"] --> FZ
  BY["benchmarks/build.yaml"] --> FZ
  TR["resources/translations"] --> RD["README.md"]
```

## Trying it
No command documented: the root README only points to `packages/freezed/README.md`.

## Cost and gotchas
Free to use in practice, but no license detected in the catalog. Dart project: Dart SDK required.

## What it is not
Not a standalone runtime library: it is code generation.
Not usable outside Dart.

## Alternatives
No alternative named in the README.

## For you
Skip it: a Dart and Flutter tool, outside a Python stack.
