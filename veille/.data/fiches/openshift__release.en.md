# openshift/release

> **CI and cluster configuration for OpenShift, for the maintainers of its components.**

## The problem
Hundreds of components need consistent builds, tests and triggers, without configuration scattered across each repository.

## What it actually does
Contains cluster manifests, component builds and the CI workflows of OKD and OCP. `ci-operator/config` describes builds and tests, Prow jobs define the triggers, often generated, and a registry provides reusable steps. Some parts are marked legacy.

## How it is wired
```mermaid
flowchart TD
  CONF["ci-operator/config"] --> OP["ci-operator"]
  JOBS["ci-operator/jobs"] --> PROW["Prow"]
  PROW --> OP
  STEPS["step-registry"] --> OP
  CORE["core-services"] --> CI["cluster CI"]
  SERV["services"] --> CI
```

## Trying it
```bash
make new-repo
```

## Cost and gotchas
Designed for the OpenShift CI infrastructure: outside this setting, the configurations do not run. Several directories are legacy, not to be copied.

## What it is not
It is neither OpenShift nor a standalone CI product. Templates are deprecated in favour of multi-stage tests.

## Alternatives
None named in the README.

## For you
Skip, unless you contribute to OpenShift, since this is a vendor's internal configuration and not a reusable tool.
