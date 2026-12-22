---
schema: 1
depot: canyongbs/aidingapp
source_readme_sha: a76ae83d7a87c21e
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker, service tiers]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier, licence à clauses commerciales]
verdict: ignorer
---

# canyongbs/aidingapp

> **Helpdesk Laravel** multi-locataire avec assistant IA, en SaaS ou auto-hébergé.

## Le problème
Demandes de support, contrats de service et actifs se suivent dans des outils séparés.

## Ce que ça fait vraiment
Gère contacts, demandes, SLA, changements, actifs, base de connaissances, tâches et messagerie.
Modules dans `app-modules`, bases tenant et landlord, portails et widgets JavaScript sur les routes API.

## Comment c'est branché
```mermaid
flowchart TD
  P["portals et widgets"] --> R["routes api.php"]
  R --> A["app"]
  A --> M["app-modules"]
  A --> T["app/Multitenancy"]
  M --> D["database/migrations"]
  K["docker web worker scheduler"] --> A
```

## Essayer
Aucune commande dans le README ; il renvoie à un guide « Local Setup ».

## Coût et pièges
Elastic License 2.0 (source disponible, pas open source). Déploiement recommandé sur AWS, Azure et Cloudflare, à ta charge.

## Ce que ce n'est pas
Pas libre de revente en service géré.
L'assistant IA s'appuie sur des services cloud externes.

## Alternatives
Non documenté.

## Pour toi
À ignorer : un helpdesk PHP complet, sans apport propre pour un profil data ou MLOps.

