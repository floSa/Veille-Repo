# danmar/cppcheck

> **Static analyser for C and C++**, on the command line or with a graphical interface.

## The problem
C and C++ bugs get through compilation and only show up at runtime.

## What it actually does
Analyses the source without running it, after preprocessing by simplecpp.
Configurations for libraries and target platforms, optional regex rules (PCRE).
Python addons, including MISRA checks.
Official VS Code extension.

## How it is wired
```mermaid
flowchart TD
  CLI["cli"] --> LIB["lib"]
  GUI["gui"] --> LIB
  LIB --> PP["externals/simplecpp"]
  CFG["cfg"] --> LIB
  PLAT["platforms"] --> LIB
  LIB --> ADD["addons"]
```

## Trying it
```bash
cmake -S . -B build
cmake --build build
make
```

## Cost and gotchas
Free under GPL-3.0; a paid premium version exists. C++11 compiler, CMake 3.22 for the CMake route. The repository has moved to cppcheck-opensource/cppcheck.

## What it is not
It is not a compiler nor a dynamic memory error detector.
Distribution packages are often behind in version.

## Alternatives
None named in the README.

## For you
Watch it if you maintain C++ extensions (inference, Python bindings); otherwise useless.
