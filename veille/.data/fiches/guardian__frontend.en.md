# guardian/frontend

> **Scala backend** of the theguardian.com site, published by the newspaper.

## The problem
Serving a large news site requires fast, cacheable responses.

## What it actually does
A set of Play Framework applications per domain, sharing common code.
Produces JSON for the external rendering service, Dotcom Rendering.
Imposes rules: a single I/O per request, under 500 ms on average, cut-off at 2 seconds.

## How it is wired
```mermaid
flowchart TD
  SBT["build.sbt"] --> ART["article/app"]
  SBT --> SPO["sport/app"]
  ART --> COM["common/app"]
  SPO --> COM
  FAC["facia/app"] --> COM
  WP["webpack.config.js"] --> TL["tools/__tasks__"]
```

## Trying it
No command in the README; see the installation guide in docs.

## Cost and gotchas
Real requirement: Scala, SBT and make, with probable internal access not described here.
License not identified by GitHub.

## What it is not
Not a reusable CMS.
Page rendering is not in this repository.

## Alternatives
not documented in the README.

## For you
Skip, except for its API performance principles (one I/O per request, everything cacheable), which transfer to a model service.
