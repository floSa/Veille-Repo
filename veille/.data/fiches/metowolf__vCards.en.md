# metowolf/vCards

> **Contact cards of Chinese companies** with logos, to identify calls and SMS.

## The problem
Numbers of banks or delivery drivers show up on the phone without a name or logo.

## What it actually does
Data in YAML and PNG, organised by category in `data/`.
A TypeScript script validates the data and generates the vCards.
Distributed via CardDAV subscription, iOS profile or archive.
Self-hosting is possible.

## How it is wired
```mermaid
flowchart TD
  YAML["data/"] --> DATA["core/data.ts"]
  SCH["schema.ts"] --> DATA
  BUILD["build.ts"] --> DATA
  BUILD --> VC["core/vcard.ts"]
  DOCK["Dockerfile"] --> BUILD
```

## Trying it
```bash
bun install
bun test
```
Commands meant for contributors.

## Cost and gotchas
Free, but no licence declared. The CardDAV subscription goes through a third-party server (`vcards.metowolf.com`).

## What it is not
It is not a spam filter.
SMS numbers starting with 106 are not listed.

## Alternatives
None named in the README.

## For you
Ignore: a China-centred directory, of no use for your work.
