# abseil/abseil-cpp

> **Google's C++ libraries** that complement the standard library, for C++ developers.

## The problem
The C++ standard library lacks utilities, or does not offer the variants suited to large codebases.

## What it actually does
C++17 code drawn from Google's internal codebase: "Swiss table" containers, strings, time, synchronisation, hashing, random numbers.
`absl::Status` and `StatusOr` handle errors; there are also logging, command line flags and debugging tools.
The `base` module is the foundation everything else depends on.

## How it is wired
Simplified layered diagram, based on the diagram provided.
```mermaid
flowchart TD
  DEV["debugging, log, flags"] --> FUN["strings, time, synchronization"]
  FUN --> CONT["container, types, memory"]
  CONT --> BASE["absl/base"]
  STAT["status"] --> BASE
```

## Trying it
No command documented in the README; Bazel and CMake are the official build systems, described in the Quickstart.

## Cost and gotchas
Free, Apache-2.0. You need a C++17 compiler. Google recommends following the main branch; LTS releases exist.

## What it is not
Not a replacement for the standard library, the README states.
The promised compatibility has conditions, to be read before adoption.

## Alternatives
No alternative named in the README, apart from the standard library.

## For you
Skip it as long as you do not write C++, since its value only shows in native extensions or inference engines.
