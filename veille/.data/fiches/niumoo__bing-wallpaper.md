---
schema: 1
depot: niumoo/bing-wallpaper
source_readme_sha: e10a9dc3959562c0
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# niumoo/bing-wallpaper

> Archive quotidienne des fonds d'écran Bing en 4K, pour les télécharger par date.

## Le problème
Bing change d'image chaque jour et les anciennes deviennent difficiles à retrouver.

## Ce que ça fait vraiment
Un programme Java collecte l'image du jour et met à jour le README, une liste complète et des archives mensuelles. Un site statique les présente en chinois et en anglais. L'archive remonte à février 2021.

## Comment c'est branché
```mermaid
flowchart TD
  P["pom.xml"] --> C["src/main"]
  C --> R["README.md"]
  C --> L["bing-wallpaper.md"]
  C --> M["picture archives"]
  L --> D["docs/day"]
  D --> J["docs/js"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit. La licence du dépôt ne donne pas de droits sur les images, qui viennent de Bing.

## Ce que ce n'est pas
Ce n'est pas un jeu d'images libre pour entraîner un modèle. Ce n'est pas un changeur de fond d'écran.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : collection décorative aux droits d'image incertains.

