# pkp/pkp-lib

> **Shared library** of the PKP scholarly publishing applications, for their developers.

## The problem
Several publishing applications (journals, monographs, preprints) share a lot of code.

## What it actually does
Provides the foundation of OJS, OCS, OMP, OPS and OHS, distributed in `lib/pkp`.
Requests go through pages, controllers and `api/v1`, relying on `classes` and `schemas`.
Plugins, jobs (citations, DOI, ORCID) and translations extend it.
Bugs for all the applications are reported here.

## How it is wired
```mermaid
flowchart TD
  pages["pages/"] --> ctrl["controllers/"]
  api["api/v1"] --> cls["classes/"]
  ctrl --> tpl["templates/"]
  cls --> sch["schemas/"]
  plug["plugins/"] --> cls
  jobs["jobs/"] --> cls
```

## Trying it
No command documented in the README.

## Cost and gotchas
Cannot be used alone: you need a PKP application. PHP required.
About 1,390 open tickets.

## What it is not
Not an application nor a general-purpose library.

## Alternatives
None named in the README.

## For you
Skip: publishing infrastructure in PHP; of interest to a data profile only to exploit the data of an OJS journal.
