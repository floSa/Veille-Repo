---
schema: 1
depot: TanStack/router
source_readme_sha: 0037edd04a340964
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# TanStack/router

> **Routeur typé** pour applications web React ou Solid, avec le framework full-stack TanStack Start.

## Le problème
Les routeurs web laissent les paramètres d'URL et les données chargées sans types.
Les erreurs n'apparaissent qu'à l'exécution.

## Ce que ça fait vraiment
Types de bout en bout sur les routes, paramètres et loaders ; paramètres de recherche validés par schéma.
Cache, préchargement et invalidation intégrés ; layouts imbriqués et gestion d'erreurs.
TanStack Start ajoute rendu serveur, streaming et fonctions serveur par-dessus le routeur.

## Comment c'est branché
```mermaid
flowchart TD
  RC["packages/router-core"] --> RR["packages/react-router"]
  RC --> RS["packages/solid-router"]
  SPC["packages/start-plugin-core"] --> RG["packages/router-generator"]
  RG --> RR
  RR --> EX["examples/"]
  RR --> E2E["e2e/"]
```

## Essayer
Aucune commande documentée dans le README ; il renvoie à la documentation du routeur et de Start.

## Coût et pièges
Gratuit, licence MIT. Projet JavaScript : Node nécessaire. Plus de 800 issues ouvertes.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque d'interface ni de gestion d'état serveur (TanStack Query est un projet distinct).
Le README ne documente pas le statut de stabilité de Start.

## Alternatives
Aucune nommée dans le README pour le routage.

## Pour toi
À surveiller : utile si tu construis un front React autour d'un modèle, inutile pour le travail data ou MLOps pur.

