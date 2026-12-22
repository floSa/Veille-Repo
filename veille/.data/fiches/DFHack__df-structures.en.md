# DFHack/df-structures

> **XML description** of Dwarf Fortress memory structures, on which DFHack relies.

## The problem
Maintaining lists of addresses and offsets by hand quickly becomes unmanageable with each new game version.

## What it actually does
Lists the fields in order, like a C++ structure definition.
Validates the files against a schema and generates the C++ headers with `codegen.pl`.
Keeps the addresses of global objects separately.

## How it is wired
```mermaid
flowchart TD
  UN["df.unit.xml"] --> CG["codegen.pl"]
  WO["df.world.xml"] --> CG
  XS["data-definition.xsd"] --> CG
  SY["symbols.xml"] --> CG
  CG --> L1["lower-1.xslt"]
  CG --> TD["generate-type-dump.py"]
```

## Trying it
No documented command; see `SYNTAX.rst` and `new-release-processing.rst`.

## Cost and gotchas
The work has to be redone with every new game version.
No declared license.

## What it is not
Not DFHack itself.
Not a generic, ready-to-reuse memory description format.

## Alternatives
None cited as an alternative; Dwarf Therapist is only mentioned for its address format.

## For you
Skip: reverse-engineering data for a game, no use in data or MLOps.
