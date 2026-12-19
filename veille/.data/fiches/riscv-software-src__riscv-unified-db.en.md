# riscv-software-src/riscv-unified-db

> YAML database of the RISC-V architecture and a tool that generates docs, headers and a simulator from it.

## The problem
The description of RISC-V (extensions, instructions, CSRs, profiles) is scattered across prose documents, hard to query and to reuse for producing code.

## What it actually does
The repository holds the data in YAML validated by JSON schemas. The `riscv-udb` tool queries it (`show instruction add`, `inspect encoding`) and generates documentation, headers, encodings and a C++ simulator (ISS). The README warns that schemas and APIs change often and that the data may be wrong; encodings are checked against LLVM. Migration from Ruby to Python is under way.

## How it is wired
Simplified diagram based on the sheet (diagram provided, reduced).
```mermaid
flowchart TD
  YAML["YAML Files"] --> SV["Schema Validation"]
  SV --> DB["Core Database"]
  IDL["IDL Compiler"] <--> DB
  CM["Configuration Manager"] --> HTML["HTML Documentation"]
  CM --> PDF["PDF Generator"]
  CM --> MAN["Manual Generator"]
```

## Trying it
```bash
uvx riscv-udb --help
uv tool install riscv-udb
riscv-udb show instruction add
riscv-udb inspect encoding fff10093 --width 32
```

## Cost and gotchas
Free; only uv is required for use. The C++ simulator needs GCC 14 or Clang 17, GMP, zlib; other tasks require go, verilator, Java 21. A license is present but not identified by GitHub.

## What it is not
Not a normative source: the data is a work in progress. Not a general-purpose tool, it only serves the RISC-V ecosystem.

## Alternatives
No alternative named in the README.

## For you
Worth watching: useful only if you work on RISC-V hardware or compilers; otherwise off-topic for a data / AI profile.
