---
schema: 1
depot: uiverse-io/galaxy
source_readme_sha: 9ba53017977494b2
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: surveiller
---

# uiverse-io/galaxy

> **Archive de 3000 éléments** d'interface en HTML et CSS, à copier dans ses pages.

## Le problème
Écrire à la main un bouton, un loader ou un interrupteur soigné prend du temps.

## Ce que ça fait vraiment
Des fichiers autonomes classés par dossier : boutons, cartes, loaders, interrupteurs, champs, formulaires, infobulles, motifs.
Ils sont versés automatiquement depuis Uiverse.io après validation des contributions.
Aucun code applicatif.

## Comment c'est branché
```mermaid
flowchart TD
  UV["Uiverse.io"] --> BTN["Buttons/"]
  UV --> CRD["Cards/"]
  UV --> LDR["loaders/"]
  UV --> TGL["Toggle-switches/"]
  UV --> INP["Inputs/"]
  RD["README.md"] --> UV
```

## Essayer
Aucune commande documentée ; le README conseille de parcourir les éléments sur Uiverse.io.

## Coût et pièges
Gratuit, MIT ; l'attribution est souhaitée mais non obligatoire. La qualité et l'accessibilité de chaque élément sont à vérifier.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque de composants cohérente ni un design system.
Les pull requests directes sont ignorées.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : réservoir pratique pour habiller une démo, sans intérêt pour le cœur data.

