# AvengeMedia/dms-plugin-registry

> **Community registry** of plugins and themes for the Dux desktop shell (DMS) for Linux.

## The problem
The extensions of a desktop shell are scattered across many authors.
Without a registry, you have to hunt for them one by one and guess their dependencies.

## What it actually does
Each plugin or theme is described by a small JSON file in `plugins/` or `themes/`.
The README is generated from `README_TEMPLATE.md`, with author, compositors and dependencies.
A marmite static site publishes the catalogue and a Nix module allows installation.
You install from the DMS settings, with the `dms` command or by cloning.

## How it is wired
```mermaid
flowchart TD
CO["CONTRIBUTING.md"] --> PL["plugins/*.json"]
PL --> RT["README_TEMPLATE.md"]
RT --> RM["README.md"]
PL --> CN["site/content"]
CN --> MY["site/marmite.yaml"]
NM["nix/module.nix"] --> PF["nix/plugins-prefetch.json"]
PF --> PL
```

## Trying it
```bash
dms plugins install {plugin-name}
dms restart
```

## Cost and gotchas
Some plugins require dependencies to be installed by hand, and those in a monorepo are copied by subfolder.
Third-party plugins are not supported by the DMS team: at your own risk.

## What it is not
Not the shell itself nor a single plugin's code: it is an index.
No licence declared for the registry.

## Alternatives
None named in the README.

## For you
Skip unless you use DMS on Linux, since nothing touches data or AI work apart from a few API quota widgets.
