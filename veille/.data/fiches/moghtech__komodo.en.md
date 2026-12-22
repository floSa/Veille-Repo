# moghtech/komodo

> **Tool for building and deploying software across many servers.**

## The problem
Deploying containers on several machines by hand is neither traceable nor automatable.

## What it actually does
A Rust core with a web interface and API drives `periphery` agents on each server, to build, deploy and manage compose stacks. CLI and Rust and TypeScript clients.

## How it is wired
```mermaid
flowchart TD
  FE["frontend"] --> CORE["bin/core"]
  CLI["bin/cli"] --> CORE
  SDK["client/core"] --> CORE
  CORE --> PER["bin/periphery"]
  CORE --> LIB["lib"]
  PER --> LIB
```

## Trying it
No documented command in the README, which points to the docs and an online demo.

## Cost and gotchas
Free under GPL-3.0, without warranty. An agent has to be installed on each server.

## What it is not
Not a Kubernetes-type orchestrator according to the README. It does not provide the servers.

## Alternatives
None named in the README.

## For you
An option for deploying model services on a few GPU machines without setting up Kubernetes.
