---
schema: 1
depot: asterdex/api-docs
source_readme_sha: 41f7eaa65560cdd4
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [compte à créer, clé d'API]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée, dépend d'un SaaS]
verdict: ignorer
---

# asterdex/api-docs

> **Documentation de l'API** de la plateforme d'échange Aster, pour intégrateurs spot et futures.

## Le problème
Intégrer un échange demande une référence exacte des points d'accès et des versions.

## Ce que ça fait vraiment
Références V3 recommandées pour futures et spot, avec réseaux de test, en anglais et en chinois.
Anciennes références V1, documentation RPC et démonstrations d'inscription de clé, de consolidation et de dépôt.
Ce dépôt ne contient pas d'implémentation de l'API.

## Comment c'est branché
Schéma d'après les liens du README.
```mermaid
flowchart TD
D["Intégrateur"] --> R["README.md"]
R --> F["Futures V3"]
R --> S["Spot V3"]
R --> L["V1 (Legacy)"]
R --> P["aster-chain-rpc.md"]
R --> C["demo/consolidation.js"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Depuis septembre 2026, les appels authentifiés V3 exigent un dépôt préalable du portefeuille principal.
La création de clés V1 est arrêtée depuis mars 2026 ; le trading engage des fonds réels.

## Ce que ce n'est pas
Pas un SDK.
Aucune licence déclarée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, sauf projet de collecte de données sur Aster, car la documentation ne vaut que pour cette plateforme.

