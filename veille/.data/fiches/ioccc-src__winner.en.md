# ioccc-src/winner

> **Archive of the winning programs** of the obfuscated C code contest, since 1984.

## The problem
The subtleties of C and the effects of bad style are hard to grasp in theory. Extreme examples show them.

## What it actually does
Arranges entries by year then by author, with sources, Makefile, judges' remarks and metadata. The README explains how to dissect them: preprocessing, indentation, lint, compilation.

## How it is wired
```mermaid
flowchart TD
  I["index.html"] --> R["README.md"]
  MK["Makefile"] --> Y["2024/"]
  Y --> FL[".filelist"]
  Y --> E[".entry.json"]
  Y --> C["1337.mk"]
  CSS["ioccc.css"] --> I
```

## Trying it
```bash
sed -e '/^#.*include/d' prog.c | cc -E
```

## Cost and gotchas
A C compiler is needed. Some programs no longer compile without changes. The README speaks of public domain while the catalogue indicates CC-BY-SA-4.0.

## What it is not
Not a model of style: the authors ask you not to code this way. Not a reusable library.

## Alternatives
No alternative named in the README.

## For you
Skip for work: curiosity reading, no data or MLOps application.
