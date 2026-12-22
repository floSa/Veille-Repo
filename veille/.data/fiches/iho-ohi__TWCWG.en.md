# iho-ohi/TWCWG

> **IHO working documents** on standards for water levels and surface currents.

## The problem
Writing the S-104 and S-111 specifications requires sharing drafts, files and comments.

## What it actually does
Gathers the editions in progress, feature catalogues, XSD schemas and samples.
Contains portrayal rules and S-158 validation checks.
Tracks issues related to S-104 and S-111.

## How it is wired
```mermaid
flowchart TD
  D104["S-104/Documents"] --> FC104["FeatureCatalogue 104"]
  D111["S-111/Documents"] --> FC111["FeatureCatalogue 111"]
  FC104 --> SCH["resources/schemas"]
  FC111 --> SCH
  SCH --> SMP["samples"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Unofficial working versions. No licence declared.

## What it is not
These are not the standards published by the IHO.
It is not software.

## Alternatives
No alternative named in the README.

## For you
Skip: niche hydrographic standardization, with no general data use.
