# iho-ohi/S-164-Sub-Group

> **S-100 test datasets and S-164 manual**, for vendors of marine charting systems.

## The problem
Validating a system conforming to the S-100 standards requires reference data and a common procedure.

## What it actually does
Gathers test data, keys, certificates and catalogues.
The manual is written in AsciiDoc in manual/dev.
Intermediate versions are published in the releases.

## How it is wired
```mermaid
flowchart TD
  STG["data/Staging"] --> EXS["data/ExchangeSets"]
  CAT["data/Catalogues"] --> EXS
  EXS --> DEV["manual/dev"]
  DEV --> DOC["manual/docs"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Staging data is for testing only and is not authoritative. No licence declared.

## What it is not
These are not charts usable for navigation.
It is not the S-101 or S-98 standard, tracked elsewhere.

## Alternatives
No alternative named in the README.

## For you
Skip: hydrographic conformance data, not meant for training or general analysis.
