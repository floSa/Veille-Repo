# apache/ozone-site

> **Sources of the new Apache Ozone site**, built with Docusaurus, for users and contributors.

## The problem
The documentation of a distributed storage system has to follow several published versions.
A site without versioning mixes the behaviours of different versions.

## What it actually does
docs contains the current version, versioned_docs keeps one snapshot per version.
docusaurus.config.js assembles documentation, blog and React pages.
progress.sh estimates the number of pages still being written.

## How it is wired
```mermaid
flowchart TD
  DOCKER["Dockerfile et compose.yml"] --> CFG["docusaurus.config.js"]
  CFG --> DOCS["docs"]
  CFG --> BLOG["blog"]
  CFG --> PAGES["src/pages"]
  VJSON["versions.json"] --> VDOC["versioned_docs"]
  DOCS --> VDOC
```

## Trying it
No command documented in the README, which points to the Docusaurus documentation.

## Cost and gotchas
Some pages are still under development. The asf-site branch carries the deployment artefacts, not the sources.

## What it is not
It is not the Apache Ozone code.
It is not a site template to reuse.

## Alternatives
No alternative named in the README.

## For you
Skip as a repository: if you are evaluating Ozone for a data lake, read the published site, not its sources.
