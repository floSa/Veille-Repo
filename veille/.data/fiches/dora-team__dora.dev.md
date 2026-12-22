---
schema: 1
depot: dora-team/dora.dev
source_readme_sha: f48c5b3cec44a954
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# dora-team/dora.dev

> **Code source du site DORA sur la performance de livraison logicielle.**

## Le problème
Mesurer et améliorer sa livraison demande des repères partagés.
Sans eux, chaque équipe invente ses indicateurs.

## Ce que ça fait vraiment
Site Hugo avec articles sur les capacités et la recherche.
Outils Svelte intégrés : Quick Check, calculateur de ROI, modèle DORA.
Hébergé sur Firebase et testé avec Playwright.

## Comment c'est branché
```mermaid
flowchart TD
  CONT["hugo/content"] --> TH["themes/dora-2025"]
  DATA["hugo/data"] --> TH
  QC["svelte/quick-check"] --> TH
  ROI["svelte/roi-calculator"] --> TH
  TH --> FB["firebase.json"]
  PW["test/playwright"] --> FB
```

## Essayer
Aucune commande documentée dans le README ; le site se consulte sur dora.dev.

## Coût et pièges
Gratuit. Code sous Apache 2.0, contenus sous CC BY 4.0 avec attribution.

## Ce que ce n'est pas
Ce n'est pas un outil qui mesure ton pipeline.
Le dépôt sert le site, pas une bibliothèque réutilisable.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller : les métriques DORA servent de référence pour cadrer une démarche MLOps.

