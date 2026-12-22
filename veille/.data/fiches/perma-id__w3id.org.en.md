# perma-id/w3id.org

> **Permanent redirects for web identifiers, useful for linked data and ontologies.**

## The problem
URLs of ontologies and vocabularies break when hosting changes.

## What it actually does
Each folder under `ids/` contains a `.htaccess` that redirects `w3id.org/name/` to the current target. Additions by pull request with automatic checking. A consortium handles operation.

## How it is wired
```mermaid
flowchart TD
  CK["tools/check"] --> IDS["ids/"]
  SV["tools/server"] --> IDS
  GD["docs/guides"] --> IDS
  RU["docs/rules"] --> CK
  AG["AGENTS.md"] --> CK
  CF["docs/.vitepress/config.js"] --> NW["docs/news"]
```

## Trying it
```bash
(cd tools/check && npm ci)
node tools/check/bin/w3id-check.js ids/my-project
```

## Cost and gotchas
Free, GitHub account required. A `.htaccess` syntax error returns 500 for the whole folder. The published contact includes name and email.

## What it is not
Does not host files, only redirects. Run by a W3C community group, without official W3C support.

## Alternatives
None cited in the README.

## For you
Watch it if you publish vocabularies or datasets with durable identifiers; otherwise no use.
