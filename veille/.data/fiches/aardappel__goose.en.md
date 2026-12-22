# aardappel/goose

> Systems language without heap or garbage collector, compiled to C, for performance programmers.

## The problem
C++ and Rust manage memory at the price of allocations, lifetime annotations or risks.

## What it actually does
Dynamic values live on data stacks managed by the compiler and freed at the end of scope.
References stay valid when arrays grow, and nested data stays contiguous.
Threads do not share memory.
The compiler produces a C file and ships TinyCC.

## How it is wired
```mermaid
flowchart TD
  std["stdlib"] --> src["src compilateur"]
  samples["samples"] --> src
  src --> rt["src/runtime"]
  src --> tcc["third_party/tinycc"]
  test["test"] --> src
  bench["bench"] --> src
```

## Trying it
```bash
git clone https://github.com/aardappel/goose
cd goose
cmake -B build -DCMAKE_BUILD_TYPE=Release -DGOOSE_BUILTIN_LIBS=all
cmake --build build --config Release
build/goose samples/01_tour.goose
```

## Cost and gotchas
CMake 3.27 and a C++20 compiler to build; programs with threads require `goose build`.

## What it is not
Not a language proven in production: the repository dates from August 2026.
The speed figures come from its own benchmarks; no escaping closures nor separate compilation.

## Alternatives
No alternative repository named: C++ and Rust only serve as points of comparison.

## For you
Watch it out of curiosity: the memory model is interesting for data processing, but the ecosystem is too young.
