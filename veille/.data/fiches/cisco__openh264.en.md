# cisco/openh264

> **H.264 codec** for encoding and decoding in C++, for real-time applications such as WebRTC.

## The problem
Encoding and decoding H.264 in real time requires an optimized, portable codec.
Without a ready-made library, video integration is out of reach.

## What it actually does
Encodes and decodes the Constrained Baseline profile up to level 5.2, in YUV 4:2:0 and Annex B streams.
Handles rate control, simulcast, temporal layers and dynamic resolution changes.
x86 and ARM assembly optimizations, C/C++ fallback elsewhere.

## How it is wired
```mermaid
flowchart TD
  CE["welsenc.cpp"] --> AP["codec_api.h"]
  AP --> EE["welsEncoderExt.cpp"]
  AP --> DX["welsDecoderExt.cpp"]
  EE --> EX["encoder_ext.cpp"]
  DX --> DC["decoder_core.cpp"]
  EX --> CM["codec/common/src/mc.cpp"]
  DC --> CM
```

## Trying it
```bash
meson setup builddir
ninja -C builddir
meson test -C builddir -v
```

## Cost and gotchas
Free, BSD license; NASM 2.10.06 or higher is required for the assembly.
Known issues beyond 3840x2160 and for compressed images over 1 MB at decoding.

## What it is not
Not a complete H.264 codec: Constrained Baseline profile only, without AVX.
Not a ready-to-use command-line video tool, the executables are for demonstration.

## Alternatives
Not documented in the README.

## For you
Skip for a data or AI profile: a low-level video building block, relevant only if you build a real-time stream.
