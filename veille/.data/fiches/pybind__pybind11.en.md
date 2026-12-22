# pybind/pybind11

> **Header-only C++ library** for exposing C++ code to Python, and the reverse.

## The problem
Writing extensions with the Python C API is verbose and prone to reference leaks.

## What it actually does
Declares modules, classes and functions in a few lines; types are deduced at compile time.
Handles overloads, exceptions, inheritance, virtual methods, smart pointers and STL containers.
Integrates NumPy and the buffer protocol, which avoids copies with Eigen.
Also lets you embed Python in a C++ program.

## How it is wired
```mermaid
flowchart TD
  USR["code de liaison C++"] --> PB["pybind11.h"]
  PB --> OBJ["pytypes.h"]
  PB --> CAST["cast.h"]
  NP["numpy.h"] --> CAST
  STL["stl.h"] --> CAST
  PB --> CLS["detail/class.h"]
  CM["pybind11Tools.cmake"] --> USR
```

## Trying it
No command documented in the README; it points to the Setuptools, Scikit-build and CMake examples.

## Cost and gotchas
Free, BSD-style license to be checked. You need a C++11 compiler and CPython 3.9+, PyPy or GraalPy.

## What it is not
Not an automatic accelerator: you have to write the C++ and the bindings.
No runtime library to link, everything is in the headers.

## Alternatives
- Boost.Python: useful if a project already depends on Boost or on very old compilers.

## For you
Adopt it if a Python loop becomes the bottleneck of a pipeline or of inference, because it is the direct bridge to C++ with NumPy.
