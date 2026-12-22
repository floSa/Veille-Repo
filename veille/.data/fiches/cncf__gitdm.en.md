# cncf/gitdm

> CNCF **developer affiliations** and scripts to attribute git contributions to companies.

## The problem
A git log gives email addresses, not the authors' employers.

## What it actually does
Hand-edited affiliation files, derived per-company lists, an email table.
The engine reads a `git log` and produces statistics per repository and per release.
Feeds DevStats roughly every four weeks.
Clearbit, FullContact and GitHub tools fill in unknown affiliations.

## How it is wired
```mermaid
flowchart TD
DEV["developers_affiliations"] --> SRC["src"]
EM["cncf-config email-map"] --> SRC
SH["gitdm / gitdm.ps1"] --> SRC
SRC --> CO["company_developers"]
SRC --> REP["src/report"]
```

## Trying it
```bash
./rerun_data.sh
./import_affs.sh
```

## Cost and gotchas
Python 2 or PyPy and Ruby; hardcoded paths in `~/dev/`.
Contains people's email addresses (GDPR); no license; Clearbit enrichment is paid.

## What it is not
Not a dataset to reuse freely.
Affiliations are sometimes uncertain, listed in `uncertain.csv`.

## Alternatives
None named; it is a fork of gitdm by Jon Corbet and Greg KH.

## For you
Worth watching for open source ecosystem analyses, after first checking the right to use the personal data.
