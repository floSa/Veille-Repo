# sirius-db/sirius

> GPU analytics engine plugged into DuckDB via Substrait, to speed up SQL queries.

## The problem
Heavy analytical queries on CPU cost time and money, and migrating to a GPU engine often means rewriting.

## What it actually does
DuckDB extension that intercepts queries in the optimiser and runs them on GPU with cuDF, without rewriting. It spills to host memory then disk, reads Parquet and the DuckDB format, and can pin tables in memory, compressed or not. Unsupported operators fall back to CPU.

## How it is wired
```mermaid
flowchart TD
  EXT["sirius-duckdb/src"] --> INC["include/sirius"]
  INC --> PLAN["src/planner"]
  PLAN --> OP["src/op"]
  SCAN["src/scan_manager"] --> OP
  COMP["src/compression"] --> SCAN
  OP --> CUDA["src/cuda"]
  TST["test/cpp"] --> OP
```

## Trying it
```bash
git clone --no-recurse-submodules https://github.com/sirius-db/sirius.git
cd sirius
git submodule update --init --depth=1 --jobs 5 duckdb substrait cucascade sirius-duckdb/duckdb sirius-duckdb/extension-ci-tools
pixi run make TEST_BUILD_TARGET=
pixi run duckdb
```

## Cost and gotchas
NVIDIA Turing GPU or newer, CUDA 12 or 13, Linux with `io_uring` allowed (check this in a container). The DuckDB 1.5 Python package does not load the extension: the pinned revision is required.

## What it is not
It is not a complete engine: no `WINDOW` functions or `ASOF JOIN`, no nested types, silent CPU fallback. Starrocks is announced, not shipped.

## Alternatives
No direct alternative named in the README.

## For you
Try it on a TPC-H workload or your Parquet aggregations if you have a GPU: the gain can be measured without touching the SQL, but coverage is still partial.
