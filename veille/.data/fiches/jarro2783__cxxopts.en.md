# jarro2783/cxxopts

> **Single-header C++ command-line option parser.**

## The problem
Parsing `argv` by hand in C++ is verbose and error-prone.

## What it actually does
Declares GNU-style short and long options, with types, default and implicit values, positionals, help groups and dedicated exceptions.

## How it is wired
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> H["include/cxxopts.hpp"]
  M["meson.build"] --> H
  B["BUILD.bazel"] --> H
  EX["src/example.cpp"] --> H
  T["test/options.cpp"] --> H
```

## Trying it
No command documented. Include the header:
```cpp
#include <cxxopts.hpp>
```

## Cost and gotchas
C++11 minimum (GCC 4.9 or clang 3.1). `-o false` does not work for a boolean. Prefer a tagged version to `master`.

## What it is not
Not a CLI framework with documented subcommands, nor a configuration file reader.

## Alternatives
No alternative named in the README.

## For you
Worth watching: useful the day you write a C++ tool around an inference engine, useless in Python.
