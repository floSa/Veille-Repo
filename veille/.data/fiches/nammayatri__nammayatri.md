---
schema: 1
depot: nammayatri/nammayatri
source_readme_sha: e0123e7287bead4b
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# nammayatri/nammayatri

> **Plateforme de mobilité** ouverte, sans commission pour les chauffeurs, née pour les autorickshaws.

## Le problème
Les intermédiaires de VTC prélèvent des commissions et dictent les conditions aux chauffeurs.

## Ce que ça fait vraiment
Le dépôt contient un backend et un frontend, avec leurs consignes de build.
La partie visible dans le code analysé est un outillage de test : tableau de bord, scénarios d'API, serveurs simulés et tests de charge.
Le cœur du service n'est pas décrit dans les extraits.

## Comment c'est branché
```mermaid
flowchart TD
  D["App.tsx"] --> L["local-api/server.py"]
  L --> R["stage_runner.py"]
  R --> S["spec_loader.py"]
  D -.-> M["mock-servers/server.py"]
  D -.-> T["load-test-service"]
  M --> P["stripe.py"]
```

## Essayer
Aucune commande dans le README : voir les README de Backend et Frontend.

## Coût et pièges
Licence AGPL-3.0 : un service modifié exposé au réseau doit publier son code.
Cartographie et cloud représentent un coût d'exploitation.

## Ce que ce n'est pas
Ce n'est pas un logiciel prêt à déployer en une commande.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf recherche d'un grand système de mobilité à étudier : rien de directement utile en IA.

