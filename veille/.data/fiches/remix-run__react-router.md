---
schema: 1
depot: remix-run/react-router
source_readme_sha: 02c00f317b5dcf7e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# remix-run/react-router

> **Le routeur pour React, utilisable comme simple bibliothèque ou comme framework complet.**

## Le problème
React ne gère pas seul les URL, le chargement des données ni le rendu serveur.
Câbler cela à la main produit du code répétitif.

## Ce que ça fait vraiment
Trois modes existent : framework, données et déclaratif.
Des paquets fournissent le cœur, l'outillage, des adaptateurs Node, Express, Cloudflare et Architect, un serveur et les routes par fichiers.
Le rendu serveur puis l'hydratation côté client font partie des usages.

## Comment c'est branché
```mermaid
flowchart TD
  B["Navigateur"] --> S["react-router-serve"]
  S --> R["entry.server.tsx"]
  R --> H["Réponse HTML"]
  H --> C["entry.client.tsx"]
  N["react-router-node"] --> R
  CF["react-router-cloudflare"] --> R
```

## Essayer
Aucune commande documentée dans le README : il renvoie vers la documentation « Getting Started ».

## Coût et pièges
Gratuit. Les changements de version majeure demandent un guide de migration (depuis v5, v6 ou v7).

## Ce que ce n'est pas
Pas une bibliothèque d'interface ni un gestionnaire d'état global.
Le mode framework ajoute son propre outillage de build : ce n'est pas obligatoire pour un simple routage.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : utile si tu construis l'interface React d'un produit IA, mais pour une démo de modèle, un outil Python suffit souvent.

