# Kong/docs.konghq.com

> **Former source code of Kong's documentation site, now abandoned.**

## The problem
Publishing the documentation of many products requires a generated and checked site.
This repository no longer fills that role.

## What it actually does
Jekyll site whose Ruby plugins produce the pages from OpenAPI specs and Lua scripts.
Tools check for broken links and handle translation.
Deployment goes through Netlify.

## How it is wired
```mermaid
flowchart TD
  API["api-specs"] --> AE["autodoc-conf-ee/run.lua"]
  AE --> NAV["autodoc-nav/run.lua"]
  NAV --> CFG["jekyll.yml"]
  CFG --> PL["app/_plugins"]
  CFG --> NET["netlify.toml"]
  NET --> BLC["broken-link-checker"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
The content is no longer updated: do not rely on it. The documentation has moved to developer.konghq.com.

## What it is not
It is not Kong's current documentation.
Nor is it the Kong gateway itself.

## Alternatives
Kong/developer.konghq.com: the repository of the current site.

## For you
Skip: archived and replaced repository.
