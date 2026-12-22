# rubygems/rubygems.org

> **Rails application** that hosts Ruby packages, for its maintainers and the curious.

## The problem
The Ruby ecosystem needs a central repository with an API and project pages.

## What it actually does
Manages users and gem pages.
Processes published gems and stores them on Amazon S3 in production, on disk in development.
Serves a compact index to clients and has an admin interface.

## How it is wired
```mermaid
flowchart TD
  CTRL["app/controllers"] --> VIEW["app/views"]
  CTRL --> POL["app/policies"]
  CTRL --> MOD["app/models"]
  CTRL --> LIB["lib/compact_index"]
  AVO["app/avo"] --> MOD
  MOD --> DB["db/schema.rb"]
```

## Trying it
No command documented in the README; setup is described in CONTRIBUTING.md.

## Cost and gotchas
Free, MIT. Ruby and the development environment are required; S3 in production.
Deployment follows a multi-step checklist.

## What it is not
Not a turnkey private repository to host yourself.
Not the `gem` command-line tool.

## Alternatives
None named in the README.

## For you
Read it as a case study of a package registry and its supply chain security, with no direct use.
