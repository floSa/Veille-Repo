# Perl/perl5

> Source code of the Perl interpreter, a general-purpose language historically geared to text.

## The problem
Manipulating text and automating system administration in a compiled language is tedious.

## What it actually does
Reads a script, tokenises it, builds operations and executes them.
Handles scalars, arrays, hashes, objects, regular expressions, Unicode and input/output.
Loads dynamic extensions and adapts to several platforms.

## How it is wired
```mermaid
flowchart TD
  I["perl.c"] --> L["toke.c"]
  L --> P["perly.c"]
  P --> O["op.c"]
  I --> E["pp.c"]
  E --> V["sv.c"]
  E --> R["regexec.c"]
  E --> IO["perlio.c"]
```

## Trying it
```bash
./Configure -des -Dprefix=$HOME/localperl
make test
make install
perldoc perl
```

## Cost and gotchas
A C toolchain is needed to compile. Dual GPL or Artistic licence, at your choice. Perl is often already present on Unix systems.

## What it is not
Not CPAN: third-party modules are distributed separately.
Compiling from source is only useful for a specific version.

## Alternatives
None named in the README.

## For you
Skip: in data and AI, Python dominates; Perl is only for maintaining existing code.
