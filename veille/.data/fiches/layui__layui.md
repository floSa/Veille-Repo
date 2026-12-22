---
schema: 1
depot: layui/layui
source_readme_sha: 9f470ed5ecac6074
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# layui/layui

> **Composants** d'interface web en HTML, CSS et JavaScript natifs, pour développeurs peu front-end.

## Le problème
Les cadres front modernes exigent une chaîne d'outils que certains projets ne veulent pas.

## Ce que ça fait vraiment
Fournit formulaires, tableaux, fenêtres, sélecteur de date et moteur de gabarits.
Un chargeur de modules assemble les composants, chacun avec son CSS.
La version 2 est documentée, la version 3 est en développement.
L'auteur dit lui-même recommander les cadres dominants.

## Comment c'est branché
```mermaid
flowchart TD
  L["lay.js"] --> LO["loader.js"]
  LO --> C["component.js"]
  C --> F["form.js"]
  C --> T["table.js"]
  C --> LA["layer.js"]
  CS["index.css"] --> M["css/modules"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit, MIT, avec une clause de non-responsabilité à lire. Documentation surtout en chinois.

## Ce que ce n'est pas
Pas un cadre réactif ni une solution de rendu serveur.

## Alternatives
Aucune nommée dans le README.

## Pour toi
L'auteur renvoie vers le courant principal et la doc est en chinois : sans intérêt pour tes démonstrateurs.

