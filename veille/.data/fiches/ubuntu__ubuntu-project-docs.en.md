# ubuntu/ubuntu-project-docs

> **Documentation of the processes** for creating, releasing and maintaining Ubuntu, for its contributors.

## The problem
A distribution's rules on governance, development and archive management are numerous.
Without a shared reference, each contributor reconstructs them from hearsay.

## What it actually does
Gathers the documentation into three pillars: governance and community, development, archive management.
It is built with Sphinx and hosted on Read the Docs.
According to the code, tools/auto-mir automates checks on requests for inclusion in main.

## How it is wired
```mermaid
flowchart TD
  RTD[".readthedocs.yaml"] --> CONF["docs/conf.py"]
  MK["Makefile"] --> CONF
  CONF --> CON["docs/contributors"]
  CONF --> SRU["docs/SRU"]
  CONF --> MIR["docs/MIR"]
  MIR --> AUTO["tools/auto-mir/auto_mir.py"]
  AUTO --> CHK["tools/auto-mir/checks"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free to read online. A license is present but not identified: read it before any reuse.

## What it is not
It is not the Ubuntu user manual.
It is not software to install.

## Alternatives
No alternative named in the README.

## For you
Skip unless you package for Ubuntu: the content is about building the distribution, not about using it in MLOps.
