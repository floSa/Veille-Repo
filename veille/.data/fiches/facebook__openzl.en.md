# facebook/openzl

> **Framework for compression specialised to the data format, for large structured volumes.**

## The problem
Generic compressors ignore the structure of data and lose ratio.

## What it actually does
You describe the data and it builds a suited compressor, readable by a single universal decompressor.
It includes a C library, C++ and Python bindings, a CLI and training tools.
Parsers provide for CSV, parquet and gguf.

## How it is wired
```mermaid
flowchart TD
  INC["include/openzl"] --> SRC["src/openzl"]
  SRC --> CPP["cpp"]
  CPP --> PY["py"]
  PARS["custom_parsers"] --> SRC
  SRC --> CLI["cli zli"]
  SRC --> TRAIN["tools/training"]
```

## Trying it
```bash
make
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release -DOPENZL_BUILD_TESTS=ON ..
make -j
```

## Cost and gotchas
C11 and C++17 compiler; MSVC poorly supported.
API and format may still change: use only tagged versions.

## What it is not
Not a drop-in replacement for zstd for every stream: the gain assumes structured data.

## Alternatives
No alternative named in the README.

## For you
Test it on your large datasets (parquet, gguf weights), as the potential storage gain is concrete.
