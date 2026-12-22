# istio/istio.io

> **Sources of the Istio service mesh documentation site, for contributors and operators.**

## The problem
Service mesh documentation drifts quickly from one version to the next if the commands are not tested.

## What it actually does
Contains the multilingual content assembled by Hugo and published by Netlify.
Maintains the current site, the preliminary version and the archives of past versions.
Automatically tests the commands of some pages against a specific version of Istio.

## How it is wired
```mermaid
flowchart TD
  CEN["content/en"] --> LAY["layouts"]
  DAT["data"] --> LAY
  CFG["hugo.toml"] --> LAY
  LAY --> SCR["scripts/build_site.sh"]
  SCR --> NET["netlify.toml"]
  PRW["prow"] --> TST["tests et pkg/test"]
```

## Trying it
```bash
make prepare-1.7.0
make update_ref_docs
```
These targets are used to prepare releases; to read the documentation, visit istio.io.

## Cost and gotchas
Free. The release creation scripts require an authenticated `gh`, GNU tools and rights on the repository.

## What it is not
It is not Istio's code. Not all pages are tested: a grey cross flags the absence of a test.

## Alternatives
No alternative named in the README.

## For you
Worth watching only if you serve models on Kubernetes with Istio, and then the published site is enough.
