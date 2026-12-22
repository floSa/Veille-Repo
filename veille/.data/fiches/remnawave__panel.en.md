# remnawave/panel

> **Proxy management panel** based on Xray-core; this repository holds its documentation.

## The problem
Administering Xray proxies through configuration files is tedious.

## What it actually does
The README says only one sentence: a proxy management tool on Xray-core.
According to the code, the repository contains the Docusaurus documentation site, not the panel.

## How it is wired
```mermaid
flowchart TD
  docs["docs/install"] --> side["sidebars.ts"]
  feat["docs/features"] --> side
  side --> conf["docusaurus.config.ts"]
  comp["src/components"] --> conf
  conf --> dock["Dockerfile"]
  dock --> caddy["Caddyfile"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
AGPL-3.0. Using a proxy requires servers at your expense and may be regulated depending on the country.

## What it is not
It is not the code of the panel itself.
No function or procedure is described in the README.

## Alternatives
None named in the README.

## For you
Skip it: proxy administration, unrelated to data or AI, and too thin a material to judge.
