---
schema: 1
depot: bex-co/bex
source_readme_sha: 76cba59e8e9a8cf3
ecrite_le: 2026-12-19
nature: service
deploiement: compilation
prerequis: [Docker]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# bex-co/bex

> Plateforme PaaS auto-hébergée, compatible Render, pilotable par des humains et des agents, pour déployer depuis Git.

## Le problème
Déployer un dépôt Git vers une URL HTTPS sans exploiter Kubernetes à la main, sur sa propre infrastructure et avec ses données chez soi.

## Ce que ça fait vraiment
Un opérateur Go transforme des manifestes `render.yaml` en ressources App, Database et KeyValue. Il construit, déploie, route et gère TLS. Dashboard, REST, GraphQL, MCP, CLI et CRD Kubernetes passent par le même cœur. Postgres et Valkey gérés, logs, rollbacks et SSH sont couverts.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A[Dashboard / CLI / MCP] --> B[bex-api]
  B --> C[lego/types CRD]
  C --> D[lego/operator]
  D --> E[Cluster API]
  E --> F[Machines Docker ou Hetzner]
```

## Essayer
```bash
git clone https://github.com/bex-co/bex.git
cd bex
bash scripts/mock-cluster.sh
export KUBECONFIG="$PWD/infra/local/bex.kubeconfig"
cd lego/operator
make install
BEX_RUNTIME=kubernetes make run
```

## Coût et pièges
Docker ou OrbStack, Go 1.25+, kubectl, kind et clusterctl. Le premier démarrage télécharge Kubernetes et Cluster API (plusieurs minutes). Hetzner en production : machines à ta charge.

## Ce que ce n'est pas
Pas prêt pour la production : le README l'écrit lui-même (alpha, API susceptibles de changer). La compatibilité Render est suivie dans un registre de parité, pas garantie. Ce n'est pas une plateforme MLOps.

## Alternatives
- Render, Heroku, Railway : services hébergés déjà aboutis, cités comme référence par le README.

## Pour toi
À surveiller : l'idée d'un PaaS que des agents pilotent via MCP est utile pour héberger des services d'inférence, mais l'alpha interdit tout usage en production.

