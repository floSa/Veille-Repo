# changkun/modern-cpp-tutorial

> **Online book** on C++ from C++11 to C++26, for developers who know old C++.

## The problem
C++ has many new features and their motivation remains obscure.

## What it actually does
Presents the features chapter by chapter with historical context.
Provides example code and solved exercises, in English and Chinese.
Available online, as PDF, EPUB and website.

## How it is wired
```mermaid
flowchart TD
  T["toc.md"] --> E["book/en-us"]
  E --> C["code/"]
  C --> X["exercises/"]
  M["Makefile"] --> P["pdf"]
  M --> W["website"]
  E --> P
```

## Trying it
```bash
make build
```

## Cost and gotchas
Free. Local building is advised with Docker; reading online avoids any installation.

## What it is not
Neither a beginners' course nor a treatise on advanced C++, as the author states.

## Alternatives
No alternative named in the README.

## For you
Worth watching: useful if you have to read the C++ of an inference engine, otherwise not a priority.
