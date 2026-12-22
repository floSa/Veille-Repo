---
schema: 1
depot: alpinejs/alpine
source_readme_sha: 0933ff55aa460f9e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# alpinejs/alpine

> **Bibliothèque** JavaScript légère qui ajoute de l'interactivité directement dans le balisage HTML.

## Le problème
Un peu d'interactivité sur une page ne justifie pas un cadre complet et sa chaîne de build.

## Ce que ça fait vraiment
Des directives dans le HTML (`x-data`, `x-for`, `x-model`) s'appuient sur un système réactif.
Des greffons ajoutent repli animé, focus, masque de saisie, morphing et persistance.
Une variante respecte les politiques CSP strictes.
Le README est surtout un guide de contribution au monorepo.

## Comment c'est branché
```mermaid
flowchart TD
  A["alpine.js"] --> R["reactivity.js"]
  A --> D["directives"]
  A --> M["magics et store.js"]
  D --> E["evaluator.js"]
  P["plugins"] --> A
  B["scripts/build.js"] --> A
```

## Essayer
```bash
npm install
npm run build
```
Ces commandes construisent le dépôt ; on inclut ensuite `packages/alpinejs/dist/cdn.js` dans une page.

## Coût et pièges
Gratuit, MIT. Node et npm seulement pour construire le dépôt, pas pour utiliser le fichier CDN.

## Ce que ce n'est pas
Pas un cadre d'application monopage avec routage et rendu serveur.
La documentation d'usage est hors du README.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Bon choix pour animer l'interface HTML d'une petite API de démonstration de modèle, sans chaîne front.

