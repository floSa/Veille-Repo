# facebook/zstd

> **Reference implementation** of Zstandard, a lossless compressor, for developers and data engineers.

## The problem
Storing and transferring large volumes is expensive.
Old compressors slow down pipelines.

## What it actually does
Offers a C API and the `zstd` command, with normal levels and negative `--fast` levels.
Block splitting, entropy coding, multithreaded compression and trained dictionaries.
Includes a decoder for legacy formats, a zlib-compatible wrapper and a random-access format in contrib.

## How it is wired
```mermaid
flowchart TD
  U["zstdcli.c"] --> F["fileio.c"]
  F --> A["zstd.h"]
  A --> C["zstd_compress.c"]
  A --> D["zstd_decompress.c"]
  C --> M["zstdmt_compress.c"]
  M --> P["pool.c"]
```

## Trying it
```bash
conan install --requires="zstd/[*]" --build=missing
cmake -S . -B build-cmake
cmake --build build-cmake
```

## Cost and gotchas
Free, dual BSD or GPLv2 licence, to be confirmed.
`make` is the reference build; other systems may drift slightly.

## What it is not
Not an archiving or backup tool.
On small files without a dictionary, the gain stays limited.

## Alternatives
- zlib: widest compatibility, slower here.
- lz4: priority on speed.

## For you
Adopt it: a reasonable default compression for parquet, logs and model archives.
