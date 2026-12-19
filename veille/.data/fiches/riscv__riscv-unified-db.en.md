# riscv/riscv-unified-db

> YAML database of the RISC-V architecture and a tool that generates docs, headers and a simulator from it.

## The problem
The description of RISC-V (extensions, instructions, CSRs, profiles) is scattered across prose, hard to query and to turn into code.

## What it actually does
Same README as riscv-software-src/riscv-unified-db (same stars and same dates: probably the same repository under another name). The `riscv-udb` tool queries the schema-validated data and generates documentation, C headers, Go and SystemVerilog generators, and a C++ simulator. It also exposes an MCP server and a VS Code extension (according to the code).

## How it is wired
```mermaid
flowchart TD
  UDB["RISC-V descriptions"] --> OBJ["database_obj.rb"]
  OBJ --> SCH["Data schemas"]
  UDB --> IDL["idl_parser.rb"]
  UDB --> GEN["Artifact generator CLI"]
  UDB --> PY["generator.py"]
  UDB --> HART["gen_cpp.rb"]
  HART --> ISS["iss.cpp"]
  UDB --> MCP["server.py"]
```

## Trying it
```bash
uvx riscv-udb --help
uv tool install riscv-udb
riscv-udb show instruction add
riscv-udb inspect encoding fff10093 --width 32
```

## Cost and gotchas
Free; uv is enough for use. C++ simulator: GCC 14 or Clang 17, GMP, zlib; other tasks: go, verilator, Java 21. License not identified by GitHub.

## What it is not
Not a validated reference: the README warns that the data may be incorrect. Not a repository distinct from the previous one, so do not count it twice.

## Alternatives
No alternative named in the README.

## For you
Worth watching: limited interest outside RISC-V design, but the MCP server over structured data is an example worth knowing.
