# bex-co/bex

> Self-hosted, Render-compatible PaaS platform, drivable by humans and agents, for deploying from Git.

## The problem
Deploying a Git repository to an HTTPS URL without running Kubernetes by hand, on your own infrastructure and with your data at home.

## What it actually does
A Go operator turns `render.yaml` manifests into App, Database and KeyValue resources. It builds, deploys, routes and handles TLS. Dashboard, REST, GraphQL, MCP, CLI and Kubernetes CRDs all go through the same core. Managed Postgres and Valkey, logs, rollbacks and SSH are covered.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A[Dashboard / CLI / MCP] --> B[bex-api]
  B --> C[lego/types CRD]
  C --> D[lego/operator]
  D --> E[Cluster API]
  E --> F[Machines Docker ou Hetzner]
```

## Trying it
```bash
git clone https://github.com/bex-co/bex.git
cd bex
bash scripts/mock-cluster.sh
export KUBECONFIG="$PWD/infra/local/bex.kubeconfig"
cd lego/operator
make install
BEX_RUNTIME=kubernetes make run
```

## Cost and gotchas
Docker or OrbStack, Go 1.25+, kubectl, kind and clusterctl. The first start downloads Kubernetes and Cluster API (several minutes). Hetzner in production: machines at your expense.

## What it is not
Not production-ready: the README says so itself (alpha, APIs likely to change). Render compatibility is tracked in a parity registry, not guaranteed. It is not an MLOps platform.

## Alternatives
- Render, Heroku, Railway: mature hosted services, cited as a reference by the README.

## For you
Worth watching: the idea of a PaaS that agents drive via MCP is useful for hosting inference services, but the alpha status rules out any production use.
