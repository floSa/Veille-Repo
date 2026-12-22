# DependencyTrack/frontend

> **Web interface of Dependency-Track, a platform for analysing software components and risks.**

## The problem
Tracking vulnerable dependencies in the software supply chain requires an overview that lock files do not give.

## What it actually does
Vue application with portfolio, vulnerability, policy and administration views.
It consumes the Dependency-Track REST API, with OIDC authentication and permission control.

## How it is wired
```mermaid
flowchart TD
  M["src/main.js"] --> R["src/router/index.js"]
  R --> C["DefaultContainer.vue"]
  C --> P["portfolio/projects/Project.vue"]
  C --> V["portfolio/vulnerabilities"]
  C --> A["Administration.vue"]
  P --> API["src/shared/api.json"]
  A --> O["oidcClient.js"]
```

## Trying it
No command documented in the README; see the documentation repository.

## Cost and gotchas
Free (Apache-2.0), but unusable without the Dependency-Track server.
v4 reaches end of life in December 2026: migrate to v5 (V5_MIGRATION.md).

## What it is not
Not the analyser itself, only its interface.

## Alternatives
- DependencyTrack/dependency-track: the main repository, entry point for evaluating the platform.
- DependencyTrack/helm-charts: for a Kubernetes deployment.

## For you
Watch Dependency-Track as a whole if you need to track vulnerabilities in the dependencies of your AI services.
