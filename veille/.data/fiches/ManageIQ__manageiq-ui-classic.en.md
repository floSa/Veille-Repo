# ManageIQ/manageiq-ui-classic

> ManageIQ's classic web interface, split from the main repository, for project contributors.

## The problem
The interface was mixed into the main `manageiq` repository, which complicated development.

## What it actually does
ManageIQ's user interface, extracted from its main repository. The README only explains how to develop it: clone `manageiq` and `manageiq-ui-classic` side by side, then open PRs on one or the other. The rest is not documented here.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart TD
  A["manageiq"] --> B["manageiq-ui-classic"]
  C["Développeur"] --> A
  C --> B
```

## Trying it
```bash
git clone git@github.com:ManageIQ/manageiq-ui-classic.git
```

## Cost and gotchas
Free, Apache-2.0. Unusable alone: the `manageiq` repository is needed alongside. 229 open issues.

## What it is not
Not a standalone application nor an installable tool: it is part of a cloud management project.

## Alternatives
No alternative named.

## For you
Ignore: a simple interface component, the README does not give enough to judge, and it only makes sense with ManageIQ.
