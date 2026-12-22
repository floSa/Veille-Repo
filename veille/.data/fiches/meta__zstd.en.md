# meta/zstd

> Fast **lossless compressor**, as a C library and command-line tool, for all developers.

## The problem
gzip costs time for an average ratio.
Small objects compress poorly for lack of context.

## What it actually does
Compresses to the zstd format, documented in RFC8878, with an adjustable speed and ratio trade-off.
Decompression speed stays stable whatever the level.
A training mode creates a dictionary for small data.
The CLI also produces and reads gz, xz and lz4.

## How it is wired
```mermaid
flowchart TD
  C["lib/common"] --> E["zstd_compress.c"]
  C --> D["zstd_decompress.c"]
  Z["zdict.c"] --> A["lib/zstd.h"]
  E --> A
  D --> A
  A --> F["fileio.c"]
  F --> CLI["zstdcli.c"]
```

## Trying it
```bash
zstd --train FullPathToTrainingSet/* -o dictionaryName
zstd -D dictionaryName FILE
cmake -S . -B build-cmake
cmake --build build-cmake
```

## Cost and gotchas
Free. Dual BSD or GPLv2 licence according to the README, not recognised by GitHub.
A dictionary must be kept in order to decompress.

## What it is not
Not a multi-file archive format, nor encryption.
The README figures come from a specific benchmark and vary with the data.

## Alternatives
- lz4: markedly faster decompression, lower ratio.
- brotli: similar ratio in the table, but slower.

## For you
Adopt it for your datasets and artifacts: good speed and ratio trade-off, stable format.
