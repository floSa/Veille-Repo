# madler/zlib

> **The C compression library** for deflate, zlib and gzip, for developers on any system.

## The problem
Compressing data in a portable, interoperable way without reimplementing deflate.
Without a common format, files cannot be exchanged between tools.

## What it actually does
Implements the formats of RFCs 1950 to 1952, with a single API in `zlib.h`.
Compression (`deflate.c`), decompression (`inflate.c`) and reading or writing gzip files (`gz*`).
The code is thread-safe, with the caveats in the FAQ, and has no third-party code in the core.
`contrib/` adds, among other things, ZIP reading (minizip), unsupported.

## How it is wired
```mermaid
flowchart TD
  api["zlib.h"] --> def["deflate.c"]
  api --> inf["inflate.c"]
  api --> gz["gzlib.c"]
  def --> trees["trees.c"]
  def --> sum["adler32.c et crc32.c"]
  inf --> sum
  zip["contrib/minizip"] --> api
```

## Trying it
```bash
./configure; make test
make install
```

## Cost and gotchas
Free, commercial use permitted according to the notice in the README; GitHub does not identify the licence.
On Windows, use the makefiles in `win32/` or `contrib/vstudio/`.

## What it is not
It is not an archiving tool: ZIP belongs to `contrib/`, without support.
It is not a recent high-throughput compressor.

## Alternatives
No alternative named in the README.

## For you
Adopt it without doing anything special: Python's `zlib` module relies on it, so your gzip files already depend on it.
