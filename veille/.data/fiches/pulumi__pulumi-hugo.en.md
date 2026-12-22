# pulumi/pulumi-hugo

> **Former Hugo module** of pulumi.com content, archived and moved into pulumi/docs.

## The problem
The hand-written content of the Pulumi site had to be edited and previewed separately.
That is no longer the case since the merge into pulumi/docs.

## What it actually does
Contains docs, blog and Learn Pulumi paths in themes/default.
The Makefile installs, serves, checks and cleans.
Archived in May 2024; the README explains how to migrate ongoing contributions.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> SB["scripts/build.sh"]
  MK --> SE["scripts/ensure.sh"]
  MK --> LI["scripts/lint"]
  SB --> TH["themes/default"]
  CFG["config/_default/config.yml"] --> TH
  DC[".devcontainer"] --> MK
```

## Trying it
```bash
make ensure
make serve
make lint
```

## Cost and gotchas
Go, Hugo, Node 18 and Yarn 1 required. All contributions now go into pulumi/docs.

## What it is not
It is not the Pulumi tool.
It is not the complete site: the CLI and SDK documentation is generated elsewhere.

## Alternatives
- pulumi/docs: the active repository where the content was moved.

## For you
Skip: archived repository, all the interest has moved to pulumi/docs.
