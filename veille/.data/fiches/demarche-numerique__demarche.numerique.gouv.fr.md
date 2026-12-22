---
schema: 1
depot: demarche-numerique/demarche.numerique.gouv.fr
source_readme_sha: 597e2351e73905de
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# demarche-numerique/demarche.numerique.gouv.fr

> **Plateforme de l'État français pour dématérialiser les démarches administratives.**

## Le problème
Les administrations doivent numériser leurs procédures sans développer chaque formulaire.

## Ce que ça fait vraiment
Application Ruby on Rails avec vues à composants et API GraphQL.
Les modèles métier persistent dans PostgreSQL ; Redis et libvips complètent.
Des tâches de maintenance, des tests RSpec et Playwright encadrent le code.

## Comment c'est branché
```mermaid
flowchart TD
  RT["config/routes"] --> V["app/views et components"]
  RT --> GQ["app/graphql"]
  V --> MO["app/models"]
  GQ --> MO
  MO --> DB["db/migrate"]
  TK["app/tasks"] --> MO
  SP["spec"] --> MO
```

## Essayer
```bash
bin/setup
bin/dev
```

## Coût et pièges
Besoin réel : Ruby, Bun, PostgreSQL 15, Redis et libvips.
En production, un reverse proxy doit réécrire `X-Forwarded-For`, sinon des protections sont contournables.

## Ce que ce n'est pas
Pas un générateur de formulaires clé en main à installer en une commande.
AGPL : un service modifié doit publier son code.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À surveiller : son API GraphQL peut servir de source de données sur des dossiers administratifs.

