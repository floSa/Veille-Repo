# nayuki/QR-Code-generator

> **QR code generation library** in six languages, with short, commented code.

## The problem
QR code generators are often opaque or limited in encoding options.

## What it actually does
Same API in Java, TypeScript/JavaScript, Python, Rust, C++ and C.
Handles all 40 versions and the 4 error correction levels.
Outputs the raw module matrix; drawing it is up to you.
Kanji and optimal segmentation in Java only.

## How it is wired
```mermaid
flowchart TD
  SEG["QrSegment.java"] --> QR["QrCode.java"]
  C["c/qrcodegen.c"] --> CPP["cpp/qrcodegen.cpp"]
  CPP --> DEMO["QrCodeGeneratorDemo.cpp"]
  PY["python/qrcodegen.py"]
  TS["qrcodegen.ts"] --> TSD["qrcodegen-output-demo.ts"]
  RS["rust/src/lib.rs"]
```

## Trying it
No command documented in the README: it shows a Java example and points to the project page.

## Cost and gotchas
Free. The README reproduces the text of the MIT licence, but the catalogue detects none: check the files before reuse.

## What it is not
It is neither a QR code reader nor a generator of ready-to-use PNG or SVG images.

## Alternatives
None named in the README.

## For you
Worth watching: the single Python file helps out for dependency-free encoding, but you have to write the rendering.
