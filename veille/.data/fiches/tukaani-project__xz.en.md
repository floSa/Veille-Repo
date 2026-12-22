# tukaani-project/xz

> **Compression library and tools** for the .xz format, with an API close to zlib's.

## The problem
gzip compresses less, and packages distributed at large scale benefit from being smaller.

## What it actually does
`liblzma` chains filters (LZMA2, BCJ) with integrity checking; the `xz` command mimics gzip's syntax.
Files typically 30% smaller than gzip, multithreaded compression, fast decompression.

## How it is wired
```mermaid
flowchart TD
  M["xz/main.c"] --> C["xz/coder.c"]
  C --> API["api/lzma.h"]
  API --> S["stream_encoder.c"]
  S --> L["lzma2_encoder.c"]
  L --> R["range_encoder.h"]
  S --> K["crc32_fast.c"]
```

## Trying it
```bash
./autogen.sh
mkdir tmp-build
cd tmp-build
../configure --disable-shared --enable-debug --prefix=$PWD/inst
make -j"$(nproc)" install
```

## Cost and gotchas
Maximum encoding costs CPU and hundreds of MB of RAM.
Licences vary by file (0BSD, LGPL, GPL): read `COPYING`.

## What it is not
Multithreaded decompression is stated as unsupported in this README.
It is not the best option when compression speed comes first.

## Alternatives
- 7-Zip or p7zip: cited, read the .xz format on other systems.
- XZ Embedded: cited, limited implementation for embedded use.

## For you
Use it as a system building block that is already there to archive datasets and models, installing it from your distribution's packages.
