# DaveGamble/cJSON

> **Minimal JSON parser in C89, in one source file and one header.**

## The problem
C has no built-in JSON and large libraries weigh down a small project.

## What it actually does
Parses, builds and serialises a `cJSON` tree. Depth limited to 1000 and replaceable allocator. `cJSON_Utils` is optional.

## How it is wired
```mermaid
flowchart TD
  B["CMakeLists.txt"] --> C["cJSON.c et cJSON.h"]
  B --> U["cJSON_Utils"]
  T["tests"] --> C
  F["fuzzing"] --> C
  APP["Projet consommateur"] --> C
```

## Trying it
```bash
mkdir build
cd build
cmake ..
make
```

## Cost and gotchas
Free. Manual memory management with `cJSON_Delete`; not thread-safe except under specific conditions.

## What it is not
No null character in strings, UTF-8 only, and no strict encoding validation. Not designed for streaming very large files.

## Alternatives
None named in the README.

## For you
A good choice for embedded C around a model; in Python it brings nothing.
