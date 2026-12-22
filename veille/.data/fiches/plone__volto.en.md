# plone/volto

> Default **React interface** of the Plone 6 CMS, for websites and intranets.

## The problem
Plone needs a modern editing interface to take advantage of its content types and permissions.

## What it actually does
Communicates with Plone through its REST API.
Provides the Pastanaga editor, based on extensible blocks.
Extends through npm add-ons, in a monorepo with separately published packages.

## How it is wired
```mermaid
flowchart TD
  W["pnpm-workspace.yaml"] --> V["packages/volto"]
  V --> R["registry"]
  V --> C["components"]
  S["volto-slate"] --> V
  T["types"] --> V
  M["Makefile"] --> D["docs/source"]
```

## Trying it
No command in the README, which points to the Plone installation documentation. An online demo is available.

## Cost and gotchas
Free, MIT. Requires a Plone server (Python) on top of Node. More than 700 open issues.

## What it is not
Not a standalone CMS: without Plone it is useless, except for the headless use documented separately.

## Alternatives
None named in the README.

## For you
Skip it: unless you have an assignment on a Plone portal, this CMS brings nothing to data or MLOps.
