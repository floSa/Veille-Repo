# Tencent/rapidjson

> Header-only C++ **JSON parser and generator**, with SAX and DOM APIs.

## The problem
Handling JSON in C++ calls for a light, fast library without heavy dependencies.

## What it actually does
`reader.h` reads a stream in SAX, `document.h` builds a DOM, `writer.h` serializes it back.
Supports UTF-8, 16 and 32, JSON Pointer, JSON Schema and a relaxed syntax.
No dependency on BOOST or the STL.

## How it is wired
```mermaid
flowchart TD
  ST["stream.h"] --> RD["reader.h SAX"]
  RD --> DOC["document.h DOM"]
  DOC --> WR["writer.h"]
  DOC --> SCH["schema.h"]
  INT["internal dtoa strtod"] --> RD
  UT["test/unittest"] --> DOC
```

## Trying it
```bash
vcpkg install rapidjson
git submodule update --init
cmake ..
ctest -V
```

## Cost and gotchas
C++ project: just copy `include/rapidjson`. CMake for the tests. License stated as MIT in the README, not identified by GitHub.

## What it is not
The README example does not handle errors.
The latest highlighted release dates from 2016 (v1.1), and more than 800 issues are open.

## Alternatives
None named as an alternative in the README.

## For you
Worth watching: relevant only if you write inference or a service in C++.
