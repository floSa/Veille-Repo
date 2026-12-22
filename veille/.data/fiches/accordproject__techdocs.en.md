# accordproject/techdocs

> **Technical documentation** of Accord Project, smart contracts, generated with Docusaurus.

## The problem
Developers of digital contracts need a single, versioned reference.

## What it actually does
Contains the Markdown pages and archived versions published on docs.accordproject.org.
`build_api_md.sh` generates the API references from the code.

## How it is wired
```mermaid
flowchart TD
  DM["docs/accordproject.md"] --> SB["website/sidebars.js"]
  DE["docs/ergo-tutorial.md"] --> SB
  SB --> DCF["docusaurus.config.js"]
  VD["versioned_docs"] --> DCF
  JD["cicero-jsdoc.conf"] --> BA["build_api_md.sh"]
  BA --> DC["docs/ref-cicero-api.md"]
```

## Trying it
No command documented.

## Cost and gotchas
Free, Apache-2.0. Project under the umbrella of the Linux Foundation.

## What it is not
It is not the code of the Accord tools.
The README barely describes the technical content.

## Alternatives
No alternative named in the README.

## For you
Skip: legal and contracts domain, far from data and MLOps.
