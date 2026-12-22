# AOMediaCodec/libavif

> A **C AVIF library** with encoding and decoding tools, for those who process images.

## The problem
Reading and writing the AVIF format requires handling AV1 codecs, bit depths and colours.

## What it actually does
Encodes and decodes all AV1 YUV formats and bit depths, with alpha.
Provides `avifenc` and `avifdec`.
A choice of codecs: libaom, dav1d, libgav1, rav1e, SVT-AV1.

## How it is wired
```mermaid
flowchart TD
  K["avifenc.c et avifdec.c"] --> A["avif.h"]
  A --> B["read.c"]
  A --> C["write.c"]
  B --> E["codec_dav1d.c"]
  C --> D["codec_aom.c"]
  C --> H["reformat.c"]
  H --> J["libyuv"]
```

## Trying it
```bash
sudo apt install libavif-dev
avifenc -q 75 input.[jpg|png|y4m] output.avif
avifdec output.avif decoded.png
```

## Cost and gotchas
When compiling, no AV1 codec is enabled by default: pick one. libyuv is recommended for speed.

## What it is not
Not an AV1 codec in itself.
Not a viewer or a Python library.

## Alternatives
No alternative named in the README.

## For you
Watch it if you store large image datasets: AVIF with `avifenc` is quick to test, but measure the effect on your models before converting.
