# libjpeg-turbo/libjpeg-turbo

> **JPEG codec accelerated with SIMD instructions**, compatible with libjpeg, for developers of imaging applications.

## The problem
Compressing and decompressing JPEG with classic libjpeg costs CPU time at scale.

## What it actually does
Implements the libjpeg APIs (v6b compatible, v7 and v8 emulation) and TurboJPEG.
Accelerates baseline and progressive JPEG with x86 SIMD and NEON.
Decodes directly into BGR, RGBA and other pixel-order buffers.
Provides the `cjpeg` and `djpeg` tools.

## How it is wired
```mermaid
flowchart TD
  TJ["src/turbojpeg.c"] --> LJ["src/jpeglib.h"]
  CJ["src/cjpeg.c"] --> LJ
  DJ["src/djpeg.c"] --> LJ
  LJ --> HUF["jchuff.c / jdhuff.c"]
  HUF --> DCT["jfdctint.c / jidctint.c"]
  DCT --> JS["simd/jsimd.h"]
```

## Trying it
No installation command in the README; see `BUILDING.md`. Option cited:
```bash
cmake -DWITH_JPEG8=1
```

## Cost and gotchas
BSD-style licenses to check in `LICENSE.md`.
Restart markers and the fast DCT at quality 98-100 make performance drop. Valgrind and MSan may give false positives.

## What it is not
Not compatible with the libjpeg v9 ABI.
Output may differ slightly from libjpeg v7 and v8 in some cases.

## Alternatives
No alternative repository named; the README compares with libjpeg.

## For you
Worth watching: a useful building block if image decoding limits a training pipeline, even if you mostly consume it through other libraries.
