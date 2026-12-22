# gcc-mirror/gcc

> **Mirror of the GNU Compiler Collection**, for several languages and architectures.

## The problem
Without a free multi-architecture compiler, C, C++ or Fortran code would depend on proprietary tools.

## What it actually does
Contains the language front ends, hardware targets and runtime libraries.
It includes libstdc++, libgomp for OpenMP, libgfortran and libgo.
A test suite accompanies the compiler.
Installation is described in the INSTALL folder and the documentation in gcc/doc.

## How it is wired
```mermaid
flowchart TD
  conf["configure et Makefile.def"] --> cfg["gcc/config/"]
  front["frontaux gcc/ada, gcc/rust"] --> cfg
  cfg --> libgcc["libgcc/"]
  libgcc --> cxx["libstdc++-v3/"]
  libgcc --> gomp["libgomp/"]
  test["gcc/testsuite/"] --> front
```

## Trying it
No command documented in the README: see the INSTALL folder.

## Cost and gotchas
Free; some libraries and manuals have different terms, file by file.
Building GCC from source takes a long time; the distribution's packages are almost always enough.

## What it is not
A mirror: bugs are reported on gcc.gnu.org.
Not a project to discover for ordinary use.

## Alternatives
None cited in the README.

## For you
Skip it as a repository to follow: you use GCC via system packages, with no need for its sources.
