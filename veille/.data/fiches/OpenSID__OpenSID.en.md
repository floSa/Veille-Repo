# OpenSID/OpenSID

> **A village information system for Indonesian rural administrations.**

## The problem
Village management lacks tools for public services and transparency.

## What it actually does
Web application with a legacy CodeIgniter part being migrated to Laravel.
Optional modules, file manager and Playwright tests.
A public version, and a premium version receiving new features six months earlier.

## How it is wired
```mermaid
flowchart TD
  I["index.php"] --> C["donjo-app/controllers"]
  C --> M["donjo-app/models"]
  M --> E["app/Models"]
  R["app/Repositories"] --> E
  X["Modules"] --> R
  T["tests/playwright"] --> I
```

## Trying it
No documented command. An online demo is available at https://demosid.opendesa.id.

## Cost and gotchas
Free in the public version; some features remain reserved for the premium version.
The README announces a GPL-3.0 that GitHub does not identify.

## What it is not
It is not a general-purpose ERP: it is designed for Indonesian villages, with documentation in Indonesian.

## Alternatives
None named in the README.

## For you
Skip, since the targeted trade is Indonesian village administration.
