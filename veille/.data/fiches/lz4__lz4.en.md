# lz4/lz4

> Very fast **lossless compression**, as a C library and command line.

## The problem
Classic compressors cost too much CPU for streams, caches and intensive transfers.
You end up compressing nothing.

## What it actually does
Block compression with an adjustable acceleration factor, and the LZ4_HC variant with a better ratio.
Decompression keeps the same speed in all modes (about 5 GB/s per core in the README benchmark).
A frame format handles streams of arbitrary length; dictionaries help small files.
The `lz4` tool goes through `lz4io.c` and the frame layer.

## How it is wired
```mermaid
flowchart TD
  CLI["programs/lz4cli.c"] --> IO["programs/lz4io.c"]
  IO --> FR["lib/lz4frame.c"]
  FR --> L4["lib/lz4.c"]
  FR --> HC["lib/lz4hc.c"]
  FR --> XX["lib/xxhash.c"]
```

## Trying it
```bash
make
make install
./vcpkg install lz4
```

## Cost and gotchas
Free. The library is BSD 2-Clause, but the `lz4` utility is GPL-2.0 or later.
`make install` may require root; most distributions already offer it as a package.

## What it is not
Not the best ratio: zlib and Zstandard compress more in the README table.
The figures come from a single core on one machine and a specific corpus.

## Alternatives
facebook/zstd: better ratio, at the cost of lower speed.

## For you
Adopt it for intermediates and caches where speed matters more than size, since decompression costs very little.
