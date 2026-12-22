# isocpp/CppCoreGuidelines

> **The good-practice rules of modern C++, led by Bjarne Stroustrup.**

## The problem
C++ allows many dangerous constructs: leaks, type errors, poorly handled concurrency.

## What it actually does
A large Markdown document states rules on interfaces, resources, memory and concurrency, for C++11 and later.
They are designed to be checked by analysis tools and introduced progressively.
A support library (GSL) accompanies them.

## How it is wired
```mermaid
flowchart TD
  CG["CppCoreGuidelines.md"] --> SPL["md-split.py"]
  SPL --> HUN["hunspell"]
  RK["remark"] --> CG
  CG --> LY["_layouts/default.html"]
  GSL["docs/gsl-intro.md"] --> CG
```

## Trying it
No command documented: you read the document.

## Cost and gotchas
Free. The online reading version is integrated by hand and may lag behind the main branch.

## What it is not
Not a style guide: names and indentation are secondary.
Not a C++ learning tutorial.

## Alternatives
None named in the README.

## For you
Worth watching as a reference if you write C++ kernels or extensions for inference; useless otherwise.
