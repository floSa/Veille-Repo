# CMSgov/price-transparency-guide

> **Official US schemas** for the pricing files that health insurers must publish.

## The problem
Without a common format, the negotiated rates published by insurers are unusable.

## What it actually does
Defines the schemas for in-network rate files, out-of-network amounts and the table of contents, with naming and monthly updates.
Examples and a validator come with the schemas.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> IN["schemas/in-network-rates"]
  RD --> TC["schemas/table-of-contents"]
  EI["examples/in-network-rates"] --> IN
  ET["examples/table-of-contents"] --> TC
  SI["in-network-rates_spec.rb"] --> EI
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. The drug file format is not yet settled; the validator only checks the JSON, not the accuracy of the data.

## What it is not
Not a price dataset: only the formats.
Governance here: a public agency, for lack of a more precise value in the list.

## Alternatives
- CMSgov/hospital-price-transparency: for hospital files.

## For you
Skip: specialized in US healthcare, reopen only if you ingest these files, which are a high-volume case.
