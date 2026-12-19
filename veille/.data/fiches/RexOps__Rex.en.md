# RexOps/Rex

> Automation framework written in Perl to manage local or remote machines over SSH.

## The problem
Automation tools impose a model and a heavy initial deployment.

## What it actually does
Rex code is Perl: you write your tasks in Perl, locally, and it manages remote machines over SSH. Push or pull, imperative or declarative, your choice. Extensible via CPAN, and via Inline and FFI::Platypus for other languages.

## How it is wired
Simplified diagram based on the card, no diagram provided.

```mermaid
flowchart LR
    R["Rexfile en Perl"] --> X["Rex local"]
    X --> S["SSH"]
    S --> H["Machines distantes"]
    C["Modules CPAN"] --> R
```

## Trying it
```bash
cpanm Dist::Zilla
dzil authordeps | cpanm
dzil listdeps | cpanm
dzil install
```

## Cost and gotchas
Free. A Perl environment is required; installation is also possible through a package manager or CPAN (see the website). The catalog detects no license.

## What it is not
Not an agent-based tool installed on every machine. Usage examples are on the website, not in the README.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it: relevant only if you know Perl; for everyday MLOps, a more widespread tool will be simpler.
