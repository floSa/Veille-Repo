---
schema: 1
depot: GoogleChrome/workbox
source_readme_sha: 93ffbd41f3d55b2c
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

# GoogleChrome/workbox

> **Bibliothèques JavaScript de service workers pour applications web progressives.**

## Le problème
Écrire à la main le cache et le mode hors ligne d'un service worker est source d'erreurs.

## Ce que ça fait vraiment
Fournit routage, pré-cache et stratégies de mise en cache, plus `workbox-build` et `workbox-cli` pour générer le service worker.

## Comment c'est branché
```mermaid
flowchart TD
  C["workbox-core"] --> R["workbox-routing"]
  C --> P["workbox-precaching"]
  P --> B["workbox-build"]
  B --> CLI["workbox-cli"]
  GP["gulp-tasks"] --> C
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. Un cache mal réglé peut servir des versions périmées aux utilisateurs.

## Ce que ce n'est pas
Pas un cadre d'application. Le README annonce une reprise par l'équipe Aurora de Chrome, sans feuille de route.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Utile seulement si un démonstrateur web doit fonctionner hors ligne.

