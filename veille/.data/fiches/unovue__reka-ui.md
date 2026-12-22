---
schema: 1
depot: unovue/reka-ui
source_readme_sha: 51a639c5e1ebcf55
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [matière insuffisante]
verdict: ignorer
---

# unovue/reka-ui

> **Composants Vue 3 sans style** et accessibles, pour construire ses propres interfaces.

## Le problème
Écrire à la main dialogues, listes et calendriers accessibles au clavier est long et sujet aux erreurs.

## Ce que ça fait vraiment
D'après le code : monorepo dont `packages/core` est la bibliothèque `reka-ui`.
Composants composés (racine, déclencheur, contenu) : dialogue, sélecteur, onglets, dates, couleurs.
Briques communes pour le focus, la fermeture extérieure et le positionnement.
Un paquet `packages/plugins` fournit un resolver et l'intégration Nuxt.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["index.ts"] --> POP["Overlays"]
  IDX --> FORM["Inputs"]
  IDX --> CAL["Dates"]
  POP --> INF["shared primitives"]
  FORM --> CTX["createContext.ts"]
  PLG["packages plugins"] --> IDX
  DOC["docs VitePress"] --> IDX
```

## Essayer
Aucune commande documentée : le README racine ne contient qu'un renvoi vers `./packages/core/README.md`.

## Coût et pièges
Gratuit (MIT). Il faut un projet Vue 3 ; les composants arrivent sans style, à habiller soi-même.

## Ce que ce n'est pas
Ce n'est pas un kit graphique prêt à l'emploi ni une bibliothèque pour React.
La fiche repose sur l'analyse du code, le README étant quasi vide.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : utile seulement pour du front Vue, pas pour les interfaces data habituelles en Python.

