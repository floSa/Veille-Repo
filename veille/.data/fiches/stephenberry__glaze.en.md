# stephenberry/glaze

> **C++23 header-only library** to serialise structures to JSON, BEVE and other formats.

## The problem
In C++, hand-writing the serialisation code for each structure is repetitive and error-prone.
Intermediate trees cost memory and time.

## What it actually does
Reads and writes directly from objects, using compile-time reflection, with no macros for aggregates.
Covers JSON, BEVE, CBOR, MessagePack, CSV, TOML, YAML, BSON and others.
Works without exceptions or RTTI, generates JSON Schema and reads as a stream with bounded memory.
An HTTP and websockets component is under active development.

## How it is wired
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> L["include/glaze"]
  T1["tests/json_test"] --> L
  T2["tests/beve_test"] --> L
  FZ["fuzzing"] --> L
  BM["benchmarks"] --> L
  EX["examples"] --> L
  DOC["docs"] --> EX
```

## Trying it
```bash
# Intégration CMake (FetchContent) : GIT_REPOSITORY https://github.com/stephenberry/glaze.git
# puis target_link_libraries(... glaze::glaze). Disponible aussi via Conan, build2 et Arch.
```

## Cost and gotchas
Free, MIT license, but you need a C++23 compiler; MSVC requires `/Zc:preprocessor`.
By default the JSON buffer must end with a null character, otherwise set `null_terminated = false`.

## What it is not
Not a Python library or a storage format.
The network API is announced as subject to change. The published benchmarks come from the project itself.

## Alternatives
- simdjson: on-demand reading, less comfortable when key order varies, according to the README.
- yyjson: JSON library compared in the README measurements.
- nlohmann: another compared option, slower in those same measurements.

## For you
Watch if you write inference or service C++; otherwise the C++23 barrier brings nothing to a Python stack.
