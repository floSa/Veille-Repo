# libexpat/libexpat

> **Streaming XML parser** written in C, to embed in other programs.

## The problem
Reading large XML documents entirely into memory is expensive for a C program.

## What it actually does
The root README only points to `expat/README.md`.
Based on the code, `xmlparse.c` parses the stream with tokenization and DTD roles, behind `expat.h`.
Hashing with entropy limits collision attacks; `xmlwf`, tests and fuzzers use the same API.

## How it is wired
```mermaid
flowchart TD
  api["expat.h"] --> parse["xmlparse.c"]
  parse --> tok["xmltok.c"]
  parse --> role["xmlrole.c"]
  parse --> sip["siphash.h"]
  wf["xmlwf.c"] --> api
  fuzz["xml_parse_fuzzer.c"] --> api
```

## Trying it
No documented command in the root README.

## Cost and gotchas
Free, MIT license. Built with CMake or configure.
Like any XML parser, keep it up to date for security fixes.

## What it is not
It is not a DOM parser: it works as a stream with callbacks.

## Alternatives
No alternative named in the README.

## For you
Skip it directly: you already use it indirectly, for example through Python's expat module, with nothing to install.
