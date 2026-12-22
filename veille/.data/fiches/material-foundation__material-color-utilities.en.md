# material-foundation/material-color-utilities

> Material 3 colour algorithms in several languages, for designers and developers.

## The problem
Choosing accessible, consistent palettes by hand for a whole interface is slow.

## What it actually does
Implements the HCT space, contrast, tonal palettes and dynamic schemes.
Extracts colours from an image by quantization and then ranks them.
C++, Dart, Java, Swift, TypeScript and Kotlin versions.

## How it is wired
```mermaid
flowchart TD
  CAM["cpp/cam"] --> PAL["cpp/palettes"]
  Q["quantize"] --> SCH["scheme"]
  PAL --> SCH
  SCH --> DYN["dynamiccolor"]
  HCT["typescript/hct"] --> TSS["typescript/scheme"]
```

## Trying it
No documented command; packages on npm and pub.dev.

## Cost and gotchas
Free, Apache-2.0. Availability varies by language.

## What it is not
Not a UI component library.

## Alternatives
None named in the README.

## For you
Worth watching for accessible dashboard palettes; otherwise marginal.
