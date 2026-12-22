---
schema: 1
depot: wireapp/wire-server
source_readme_sha: ad6043f2aa515b18
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# wireapp/wire-server

> **Backend** de la messagerie Wire, pour organisations qui veulent l'héberger elles-mêmes.

## Le problème
Utiliser une messagerie d'équipe hébergée par un tiers expose les échanges à son infrastructure.

## Ce que ça fait vraiment
Contient les microservices : comptes (brig), conversations (galley), notifications (gundeck), fichiers, SSO.
Code Haskell partageant des bibliothèques d'API, avec Cassandra et Postgres.
Fournit des charts Helm pour Kubernetes.

## Comment c'est branché
```mermaid
flowchart TD
  WA["libs/wire-api"] --> BR["brig"]
  WA --> GA["galley"]
  GU["gundeck"] --> GA
  SP["spar : SSO"] --> HS["hscim"]
  BR --> CS["Cassandra et Postgres"]
  GA --> CS
  CH["charts/wire-server"] --> BR
```

## Essayer
```bash
make docker-deps docker-intermediate docker-services
make docker-intermediate docker-services
```

## Coût et pièges
La compilation est lourde et peut manquer de mémoire (erreur 137). En production, passer par `wire-server-deploy` sur Kubernetes.
Les communications internes ne sont pas authentifiées : réseau privé obligatoire.

## Ce que ce n'est pas
Ce n'est pas l'application cliente. La marque Wire n'est pas concédée, et la licence est AGPL.
Le mode `dist/run-services` sert aux essais locaux, pas à la production.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car exploiter une messagerie en Haskell sur Kubernetes n'apporte rien à un travail data ou IA.

