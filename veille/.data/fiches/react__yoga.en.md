# react/yoga

> Embeddable flexbox **layout engine** in C++, for authors of interface frameworks.

## The problem
Reproducing flexbox computation consistently outside a browser is complex.

## What it actually does
The C++20 core computes positions from styles and nodes. It is bound to Android via JNI and to the web via WebAssembly. Tests are generated from Chrome's rendering.

## How it is wired
```mermaid
flowchart TD
  ST["yoga/style"] --> AL["yoga/algorithm"]
  ND["yoga/node"] --> AL
  AL --> J["java/jni"]
  AL --> JS["javascript/src"]
  GN["gentest"] --> TS["tests/generated"]
  TS --> AL
```

## Trying it
```sh
./unit_tests Debug
./unit_tests Release
```

## Cost and gotchas
Free under MIT. CMake and a C++20 compiler; yarn classic to generate the tests.

## What it is not
Not a display library: it computes positions, without drawing.

## Alternatives
Not documented.

## For you
Skip, since it is a low-level interface building block with no data or AI use.
