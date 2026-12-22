# jpsim/Yams

> **A YAML parser and generator for Swift, built on LibYAML.**

## The problem
Handling YAML in Swift without a library means calling LibYAML in C.

## What it actually does
Three API levels: `Codable` types, standard Swift types, and the native `Yams.Node` tree.
Encodes and decodes in both directions.
Integrates with Combine via `TopLevelDecoder` and can produce `NSMutable*` collections.

## How it is wired
```mermaid
flowchart TD
  C["Sources/CYaml parser.c"] --> P["Parser.swift"]
  P --> N["Node.swift"]
  N --> K["Constructor.swift"]
  N --> D["Decoder.swift"]
  E["Encoder.swift"] --> N
  N --> M["Emitter.swift"]
```

## Trying it
```bash
cmake -B /path/to/build -G Ninja -S /path/to/yams -DCMAKE_BUILD_TYPE=Release
cmake --build /path/to/build
```

## Cost and gotchas
Requires Xcode 14+ or Swift 5.7+ (or CMake and Ninja).
Decoding to standard types is the most costly, since inference is done in advance.

## What it is not
It is not a Python library nor a schema validator.

## Alternatives
None named in the README.

## For you
Skip outside Swift development, since Python has its own YAML parsers.
