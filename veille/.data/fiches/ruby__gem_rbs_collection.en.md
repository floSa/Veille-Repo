# ruby/gem_rbs_collection

> **Community collection of RBS type signatures for untyped Ruby gems.**

## The problem
Many gems ship no signatures, which leaves the type checker blind.

## What it actually does
Stores RBS files in one folder per gem under `gems/`. The `rbs collection` command resolves and installs them, then `rbs` and `steep` load them without configuration. Scripts help create and check entries.

## How it is wired
```mermaid
flowchart TD
  INIT["bin/init_new_gem"] --> GEMS["gems/"]
  CHK["check-untyped-call.rb"] --> GEMS
  GEMS --> STR["gems/stripe/"]
  GEMS --> AR["gems/activerecord/"]
  DOC["docs/CONTRIBUTING.md"] --> INIT
```

## Trying it
```bash
rbs collection init
rbs collection install
```

## Cost and gotchas
Free, for a Ruby project with RBS. Quality can vary from one gem to another.

## What it is not
It is not a type checker, only definitions. It is not maintained by the authors of each gem.

## Alternatives
None named in the README.

## For you
Skip, since it only concerns the typing of Ruby code, absent from a data stack in Python.
